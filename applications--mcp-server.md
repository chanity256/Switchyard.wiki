# MCP server

Active contributors: chanity256

The MCP server exposes Switchyard's retrieval tools over the Model Context Protocol so AI assistants (Copilot, Claude Desktop) can query the knowledge base. It is a stdio JSON-RPC 2.0 server: every line of stdout must be a valid JSON-RPC message, and all logging goes to stderr. It is started with `PYTHONPATH=src python -m mcp_server.server`.

## Directory layout

```
src/mcp_server/
├── server.py            # stdio main loop, entry point
├── protocol_handler.py  # JSON-RPC parsing, method routing, tool registry
└── tools/
    ├── query_knowledge_hub.py
    ├── list_collections.py
    ├── get_document_summary.py
    └── agentic_search.py
```

## Key abstractions

| Abstraction | Location | Role |
|---|---|---|
| `MCPServer` | `src/mcp_server/server.py` | stdio read loop; parses each line, delegates to a message handler, writes only JSON-RPC responses to stdout |
| `ProtocolHandler` | `src/mcp_server/protocol_handler.py` | JSON-RPC 2.0 validation, method routing (`initialize` / `tools/list` / `tools/call`), error-code mapping |
| `ToolDefinition` | `src/mcp_server/protocol_handler.py` | declarative tool entry: name, description, input schema, handler |
| `ToolInvalidParams` | `src/mcp_server/protocol_handler.py` | exception tools raise for bad arguments; maps to -32602 instead of -32603 |
| `AgenticSearchTool` | `src/mcp_server/tools/agentic_search.py` | indexless agentic retrieval via the sirchmunk sidecar, with `PathGuard` enforcement |

## How it works

**Transport and stdout discipline.** `MCPServer.serve()` reads stdin line by line. Invalid JSON produces a `-32700` parse error; a `shutdown` method ends the loop. Any exception inside a handler is caught and converted to a `-32603` response — the stdout channel is never polluted with tracebacks. Logs go to stderr and, when config loads, to the daily file under `logs/app/`.

**Protocol.** `ProtocolHandler` implements the MCP 2025-06-18 protocol version (`PROTOCOL_VERSION` in `src/mcp_server/protocol_handler.py`). `initialize` returns `serverInfo` plus `capabilities.tools`; notifications (no `id`) return no response; unknown methods get `-32601`. Error codes follow JSON-RPC 2.0: -32600 invalid request, -32601 method not found, -32602 invalid params, -32603 internal error (message text hidden to avoid leaking internals).

**Tools.** `build_default_protocol_handler()` in `src/mcp_server/server.py` registers three core tools, all lazily initialized so startup triggers no network or model loading:

- `query_knowledge_hub` — hybrid retrieval (dense + BM25 + RRF + optional rerank) against the indexed stores.
- `list_collections` — lists the available collections.
- `get_document_summary` — summary of an ingested document.
- `agentic_search` — registered only when `agentic_search.enabled=true` in settings; with no config it stays off, keeping the `tools/list` contract stable.

**The agentic_search tool.** Distinct from `query_knowledge_hub`, it targets exact identifiers, non-PDF formats, and multi-hop cross-file questions by calling the sirchmunk sidecar over HTTP (see [Agentic search](features--agentic-search)). Its `run()` validates arguments before anything is sent: `query` must be non-empty, `mode` is `FAST` or `DEEP` (DEEP gated by the `allow_deep` config), and every `paths` entry must pass `PathGuard` against the configured allowed roots — a violation raises `ToolInvalidParams` (-32602) and no request is made (fail-closed). A `collection` argument restricts retrieval to files ingested into that collection via `CollectionPathResolver` (mutually exclusive with `paths`; an empty resolved set returns a zero-evidence result without calling the sidecar). Sidecar outages degrade to an `isError: true` response rather than a false -32603. Citations carry character offsets but no page numbers. Each call records its own trace via `TraceContext`.

## Integration points

- Pulls backends from the pluggable libs layer (`src/libs/`), same factories as the Web UI and CLI; see [Pluggable libs](systems--pluggable-libs).
- Calls the sirchmunk sidecar only through `src/libs/agentic_search/http_backend.py` — the main venv never imports `sirchmunk` (see [Sidecars](applications--sidecars)).
- Writes traces to the shared JSONL trace store consumed by the Web UI trace pages.
- Design rationale and SDK comparison: `docs/analysis/MCP_PROTOCOL_LAYER_ANALYSIS.md`.

## Entry points for modification

- New tool: create a module under `src/mcp_server/tools/` following the existing definition pattern (lazy init, injectable dependencies), then register it in `build_default_protocol_handler()`.
- Protocol changes: `src/mcp_server/protocol_handler.py` — bump `PROTOCOL_VERSION` only with care; e2e tests assert stdout line-by-line, so response shape changes ripple into `tests/e2e/`.
- Sidecar behavior changes: read `docs/frozen/03_SIRCHMUNK_INTEGRATION_SPEC_frozen.md` and `docs/frozen/18_AGENTIC_COLLECTION_ISOLATION_SPEC_frozen.md` first.

## Key source files

| File | Purpose |
|---|---|
| `src/mcp_server/server.py` | stdio loop, `shutdown` sentinel, tool registration |
| `src/mcp_server/protocol_handler.py` | JSON-RPC parsing, error codes, tool registry |
| `src/mcp_server/tools/query_knowledge_hub.py` | main hybrid retrieval tool |
| `src/mcp_server/tools/list_collections.py` | collection listing tool |
| `src/mcp_server/tools/get_document_summary.py` | document summary tool |
| `src/mcp_server/tools/agentic_search.py` | sidecar-backed agentic tool with PathGuard |
