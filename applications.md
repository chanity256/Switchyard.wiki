# Applications

Active contributors: chanity256

Switchyard ships as four deployable units: an MCP stdio server for AI assistants, a set of command-line scripts, a FastAPI + Next.js Web UI, and three model-serving sidecar processes. All of them share the same `config/settings.yaml` and the same storage layer; they differ only in how they expose retrieval and ingestion to callers.

## Pages

- [MCP server](applications--mcp-server) — stdio JSON-RPC server (`src/mcp_server/`) exposing `query_knowledge_hub`, `list_collections`, `get_document_summary`, and a conditionally registered `agentic_search` tool. This is the interface for Copilot, Claude Desktop, and other MCP clients.
- [CLI](applications--cli) — the operator entry points in `scripts/`: `scripts/ingest.py`, `scripts/query.py`, `scripts/evaluate.py`, `scripts/start_api.py`, plus maintenance utilities like `scripts/check_redlines.py` and `scripts/measure_process.py`.
- [Web UI](web-ui/index.md) — the primary interface: a FastAPI backend (`src/api/`) hosting a statically exported Next.js frontend (`frontend/`) on 127.0.0.1:8600, with chat plus seven admin pages.
- [Sidecars](applications--sidecars) — three isolated helper processes (sirchmunk :8584, pageindex :8585, ocr :8586), each in its own venv, managed by `scripts/sidecar_manager.py`.

## Where to start

For installation and startup commands see [Getting started](overview--getting-started); for how the units layer together see [Architecture](overview--architecture). The sidecar HTTP red line (the main venv never imports sidecar libraries) is covered in [Sidecars](applications--sidecars) and the `http_backend` pattern in [Pluggable libs](systems--pluggable-libs).
