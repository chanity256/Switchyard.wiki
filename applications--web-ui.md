# Web UI

Active contributors: chanity256

## Purpose

The Web UI is Switchyard's primary interface: a chat home page backed by streaming WebSocket retrieval plus seven admin pages for ingestion, traces, data browsing, evaluation, and playground queries. It is a two-part application that ships as one process: a FastAPI backend in `src/api/` and a statically exported Next.js frontend in `frontend/` that the same FastAPI process serves from disk on 127.0.0.1:8600. There is no separate frontend server and no CORS dance in normal operation; the browser talks to one origin over HTTP and WebSocket.

The layer was migrated from the sirchmunk WebUI design (mode and frontend code reused, backend rewritten) and is specified in `docs/frozen/06_WEBUI_CHAT_SPEC_frozen.md` with sidecar-streaming additions in `docs/frozen/09_WEBUI_SIDECAR_SPEC_frozen.md`.

## Directory layout

```
src/api/
├── app.py            # create_app() factory: middleware, routers, static mount
├── deps.py           # ServiceContainer (lazy services) + auth dependency
├── security.py       # token validation, loopback guard, WS handshake auth
├── errors.py         # ApiError + unified error envelope handlers
├── tasks.py          # TaskManager, SQLite-backed background tasks
├── chat_wiring.py    # ChatServices: per-turn engines, capabilities
├── static.py         # SPAStaticFiles single-port hosting
├── routes/           # one module per resource (chat, ingestion, traces, ...)
└── schemas/          # pydantic request/response models

frontend/
├── app/              # Next.js App Router pages (chat home + 7 admin pages)
├── components/       # chat, dashboard, documents, evaluation, ingestion, search, tasks
└── lib/              # api client, WS clients, per-domain data helpers
```

## How it works

```mermaid
flowchart TD
  B[Browser] -->|"HTTP + WS /api/v1/*"| API["src/api/ FastAPI<br/>(127.0.0.1:8600)"]
  API --> SVC["Service layer<br/>src/observability/dashboard/services/"]
  API --> TM["TaskManager<br/>src/api/tasks.py (SQLite)"]
  SVC --> QE["Query engine / Chat engine<br/>src/core/"]
  SVC --> ING["Ingestion pipeline<br/>src/ingestion/"]
  SVC --> SC["Sidecar HTTP clients<br/>src/libs/agentic_search/, tree_search/"]
  B -->|static assets| API
```

Key properties:

- **Single port.** The Next.js build output (`frontend/out/`) is mounted at `/` by `src/api/static.py` after every API route is registered. Unmatched paths fall back to the root `index.html` for client routes; anything under `/api` never falls back to HTML.
- **Zero-IO app factory.** `create_app()` in `src/api/app.py` builds no connections. The `ServiceContainer` in `src/api/deps.py` lazily constructs services on first use, which keeps tests cheap and lets fakes be injected whole.
- **One token.** All `/api/v1` routes require `Authorization: Bearer <RAG_API_TOKEN>` via the `require_auth` dependency; WebSocket endpoints authenticate at handshake instead (see below). This token is independent of the sidecar tokens because it lives in a browser.
- **Loopback-first.** With no token configured the server refuses to bind anything but a loopback address, and fails fast at startup otherwise (`src/api/security.py`).

## Auth model

| Channel | Mechanism | Where |
|---|---|---|
| REST | `Depends(require_auth)` on the whole `/api/v1` router | `src/api/routes/__init__.py`, `src/api/deps.py` |
| WebSocket | `?token=` query parameter or `Authorization` header, checked before accept | `src/api/security.py` (`verify_ws_token`) |
| Health | Unauthenticated, reports reachability only | `src/api/routes/health.py` |

## Pages in this section

- [Backend](applications--web-ui--backend) — FastAPI app factory, route modules, service container, security, static hosting.
- [Chat](applications--web-ui--chat) — the `/api/v1/chat` WebSocket protocol, per-turn engines, session store, and the frontend chat stack.
- [Background tasks](applications--web-ui--background-tasks) — TaskManager, ingestion and evaluation task submission, task event streaming.
- [Frontend](applications--web-ui--frontend) — Next.js static export, page and component map, lib helpers, testing setup.

## Integration points

- Startup: `scripts/start_api.py --serve-ui --force --manage-sidecar` (see [CLI](applications--cli) for the full flag set). `--manage-sidecar` launches the sidecars listed in [Sidecars](applications--sidecars) and reaps them on Ctrl-C.
- Services: routes delegate to the shared service layer in `src/observability/dashboard/services/` rather than importing the pipeline directly.
- Traces: query and ingestion traces shown in the UI come from the JSONL files described in [Observability](systems--observability).
- Retrieval modes: the mode selector in chat resolves against capabilities computed in `src/api/chat_wiring.py`; the mode router itself is covered in [Chat modes](features--chat-modes).
- REST reference: every route and schema is listed on [REST endpoints](api--rest-endpoints).

## Entry points for modification

| Change | Start here |
|---|---|
| New REST resource | add a module under `src/api/routes/`, register it in `src/api/routes/__init__.py`, add schemas under `src/api/schemas/` |
| New admin page | add a directory under `frontend/app/`, an entry in `frontend/lib/nav.ts` |
| Auth or binding rules | `src/api/security.py` (pure functions, shared by HTTP and WS) |
| Static hosting behavior | `src/api/static.py` |

## Key source files

| File | Role |
|---|---|
| `src/api/app.py` | App factory, middleware stack, router registration order |
| `src/api/deps.py` | `ServiceContainer`, per-service `Depends` getters |
| `src/api/security.py` | Token handling, loopback guard, WS handshake auth |
| `src/api/routes/__init__.py` | `/api/v1` router aggregation and WS router split |
| `src/api/static.py` | `SPAStaticFiles` and static dir resolution |
| `scripts/start_api.py` | Process entry: settings, sidecar management, uvicorn |
