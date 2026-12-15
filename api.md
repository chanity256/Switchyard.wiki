# API surface

Active contributors: chanity256

## Purpose

The Web UI backend is a FastAPI application assembled in `src/api/app.py`: health and `/api/v1` routers, CORS and security-header middleware, error handlers, and a last-registered static UI mount. This section indexes the API documentation.

## Pages

- [REST endpoint reference](api--rest-endpoints) — every HTTP and WebSocket route, grouped by router, with auth rules and the background-task pattern. Read this when you need the exact method/path or response codes for a frontend or CLI call.

## Related pages

- [Web UI](applications--web-ui) — the frontend that consumes this API, including the chat WebSocket client and dashboard pages.
- [MCP server](applications--mcp-server) — the other protocol surface: a stdio JSON-RPC server exposing `query_knowledge_hub`, `list_collections`, `get_document_summary`, and (when enabled) `agentic_search` as MCP tools. It shares the core query engine with the REST API but has no HTTP routes; see that page for its tool schemas and the stdout-is-JSON-RPC-only rule.
