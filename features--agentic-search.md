# Agentic search

Indexless agentic retrieval over live files via the Sirchmunk sidecar: grep-based lexical recall (`rg`/`rga`) driven by LLM query analysis and iterative multi-hop exploration. It complements the default hybrid path for exact identifiers, non-PDF formats, and cross-file questions — and is default off.

Active contributors: chanity256

## Purpose

Sirchmunk searches the filesystem directly rather than a vector index, so it sees formats the ingestion pipeline does not index (md, docx, xlsx, pptx) and can chase multi-hop questions across files. Because it executes LLM-driven tool calls against arbitrary paths, the hard red line is that the main venv never `import sirchmunk` — all access goes over HTTP to a sidecar process, with path whitelisting enforced on the caller side.

## Directory layout

- `src/libs/agentic_search/` — pluggable backend package: request/response contract, HTTP backend, PathGuard, collection scoping.
- `src/mcp_server/tools/agentic_search.py` — the standalone MCP tool.
- `src/core/query_engine/agentic_trigger.py` — third-route trigger policy.
- `src/core/query_engine/hybrid_search.py` — third-route injection into hybrid search.
- `scripts/sirchmunk/` — sidecar launcher (`start_sidecar.sh`), separate venv, port 8584.

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| Request/response contract | `src/libs/agentic_search/base_agentic_search.py` | `AgenticSearchRequest`/`Response`, `VALID_MODES` = FAST/DEEP, error hierarchy |
| HTTP backend | `src/libs/agentic_search/http_backend.py` | POST to sidecar `/api/v1/search`, SSE streaming relay for progress |
| Result converter | `src/libs/agentic_search/converter.py` | sidecar evidence → `RetrievalResult` (character offsets in metadata, page always None) |
| PathGuard | `src/libs/agentic_search/path_guard.py` | two-layer path whitelist enforcement |
| Collection scoping | `src/libs/agentic_search/collection_paths.py` | collection → delimited file set from ingestion history |
| Upload roots | `src/libs/agentic_search/local_roots.py` | `ensure_local_roots` for AR-series upload directory coverage |
| Factory | `src/libs/agentic_search/agentic_search_factory.py` | config-keyed backend registration (`fake` for offline tests) |
| Fake backend | `src/libs/agentic_search/fake_backend.py` | deterministic offline test double |
| Trigger policy | `src/core/query_engine/agentic_trigger.py` | `AgenticTrigger.should_trigger` decision with reason |

## How it works

```mermaid
sequenceDiagram
    participant C as Caller (MCP tool or HybridSearch)
    participant PG as PathGuard
    participant B as SirchmunkHttpBackend
    participant S as sirchmunk sidecar :8584
    C->>PG: validate_paths(request paths)
    PG-->>C: realpath-normalized paths (fail-closed on violation)
    C->>B: search(request)
    B->>S: POST /api/v1/search (Bearer token)
    S-->>B: evidence + log events (SSE when streaming)
    B-->>C: AgenticSearchResponse
    C->>PG: filter_evidence_paths(citations)
    PG-->>C: allowlist-only evidence
```

### Trigger strategies (third route)

`AgenticTrigger` answers one question: should this query auto-trigger agentic retrieval? Strategy is set by `agentic_search.trigger`:

- `tool_only` (default) — never auto-triggered; only the MCP tool calls it explicitly.
- `fallback` — triggers when the fused main path is weak: top score below `trigger_score_threshold` (default 0.5, an **uncalibrated placeholder** — scores are raw logits and must be calibrated on a separate set, never the evaluation golden set) or result count below `trigger_min_results`.
- `always` — every query; experiments/evaluation only.

`hybrid_search.py` activates the route only when an `agentic_retriever` is injected **and** `agentic_search.enabled=true`; when triggered, agentic results go through dedup/expansion (`src/core/query_engine/agentic_dedup.py`) then into RRF fusion. Untriggered queries leave no agentic fields in the trace.

### PathGuard: two-layer protection

The sidecar's `paths` parameter is **not** a security boundary — its ReAct `file_read` tool can read any absolute path the LLM requests, and the sidecar does not enforce `SIRCHMUNK_ALLOWED_PATHS` itself. So the caller enforces the whitelist:

1. **Pre-call** (`validate_paths`): realpath normalization, symlink-escape rejection, allowed-roots check, `denied_substrings` (default `.env`, `.git`, `data/db`), existence. Any violation rejects the whole request (fail-closed, no HTTP call). In the MCP tool this surfaces as `-32602` invalid params.
2. **Post-call** (`filter_evidence_paths`): evidence and citation paths are silently filtered to the allowlist, defending against prompt-injection-driven reads. Relative evidence paths are resolved against plausible bases and dropped if they cannot be resolved to an existing in-allowlist file. URL evidence (`http(s)://`) is kept.

### Collection isolation (AC series)

The sidecar knows nothing about collections. `CollectionPathResolver` derives the delimited path set for a collection from the ingestion history v2 `success` records (keyed `(source_path, collection)`): each `source_path` is normalized against the project root (not CWD), run through `validate_paths`, realpath-deduped, and sorted. An empty set short-circuits to zero evidence — it never silently degrades to full `allowed_roots`. In the MCP tool, `collection` and `paths` are mutually exclusive. This narrows the retrieval starting points and citations; it is scoping, not a security boundary. Upload-directory coverage of agentic retrieval is handled by the AR series via `local_roots.py`.

### FAST vs DEEP

- **FAST**: greedy keyword search, seconds.
- **DEEP**: iterative multi-hop exploration, tens of seconds; gated by `allow_deep` server config.

## Default off, and the evidence

`agentic_search.enabled` defaults to `false` in `src/core/settings.py`. Benchmark suites (`scripts/benchmark_*sb*`, `docs/frozen/25_SIRCHMUNK_HYBRID_BENCHMARK_FOLLOWUP_SPEC_frozen.md`, `docs/frozen/27_SIRCHMUNK_HYBRID_REAL_CORPUS_BENCHMARK_SPEC_frozen.md`) compared Sirchmunk FAST/DEEP against hybrid search on real corpora; the conclusion was to keep hybrid as the default production path and agentic as an opt-in complement, with the trigger thresholds left uncalibrated rather than shipped as fake precision.

## Integration points

- MCP server: `agentic_search` tool registered only when enabled (`src/mcp_server/server.py`); see [../applications/mcp-server.md](applications--mcp-server).
- Hybrid search third route: see [../systems/query-engine.md](systems--query-engine).
- Chat/Playground expose it as a selectable mode; see [chat-modes/index.md](chat-modes/index.md).
- Sidecar lifecycle, ports, and env files: [../applications/sidecars.md](applications--sidecars).

## Entry points for modification

- New backend: subclass `BaseAgenticSearch` and register in `src/libs/agentic_search/agentic_search_factory.py`.
- Guard policy changes: `src/libs/agentic_search/path_guard.py` (contract frozen per S1.3 — `collection_paths.py` composes it rather than altering it).
- Trigger calibration: `src/core/query_engine/agentic_trigger.py` constants and `AgenticSearchConfig` in `src/core/settings.py`; read `docs/frozen/03_SIRCHMUNK_INTEGRATION_SPEC_frozen.md` and the AC/AR specs first (the read-guard hook requires it).

## Key source files

| File | Purpose |
|---|---|
| `src/libs/agentic_search/http_backend.py` | HTTP + SSE transport to the sidecar |
| `src/libs/agentic_search/path_guard.py` | pre-call validation and post-call evidence filtering |
| `src/libs/agentic_search/collection_paths.py` | collection → delimited path set |
| `src/core/query_engine/agentic_trigger.py` | tool_only / fallback / always policy |
| `src/core/query_engine/hybrid_search.py` | third-route injection and fusion |
| `src/mcp_server/tools/agentic_search.py` | MCP tool with lazy init and -32602 validation |
