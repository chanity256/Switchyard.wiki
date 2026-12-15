# Web UI backend

Active contributors: chanity256

## Purpose

`src/api/` is the FastAPI layer behind the Web UI. Its job is protocol adaptation only: auth, CORS, error formatting, serialization, and routing. Business logic lives in the service layer (`src/observability/dashboard/services/`) and in `src/core/`; the API layer never reaches into the pipeline itself.

## Directory layout

```
src/api/
├── app.py          # create_app(): middleware order, routers, static mount
├── deps.py         # ServiceContainer + Depends getters + require_auth
├── security.py     # pure auth functions (HTTP + WS)
├── errors.py       # ApiError and unified error envelope
├── tasks.py        # TaskManager / TaskStore (background tasks)
├── chat_wiring.py  # ChatServices and compute_capabilities
├── static.py       # SPAStaticFiles single-port hosting
├── routes/         # chat, ingestion, documents, evaluations, traces, search, ...
└── schemas/        # pydantic models, one module per resource
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `create_app` | `src/api/app.py` | Zero-IO factory; services injected for tests |
| `ServiceContainer` | `src/api/deps.py` | Lazy singletons: config, data, traces, chat, search, ingestion, evaluation |
| `require_auth` | `src/api/deps.py` | HTTP Bearer dependency applied to the whole `/api/v1` router |
| `ApiError` | `src/api/errors.py` | Typed error mapped to a uniform JSON envelope |
| `TaskManager` | `src/api/tasks.py` | SQLite-backed background tasks, see [Background tasks](applications--web-ui--background-tasks) |
| `ChatServices` | `src/api/chat_wiring.py` | Chat wiring, see [Chat](applications--web-ui--chat) |
| `SPAStaticFiles` | `src/api/static.py` | Static export hosting with client-route fallback |

## How it works

### App assembly

`create_app()` in `src/api/app.py` resolves the token via `validate_api_binding` (fail-fast on a non-loopback bind without a token), builds or accepts a `ServiceContainer`, and registers middleware in a deliberate order: error conversion innermost, then `SecurityHeadersMiddleware` (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`), then CORS outermost so every response, including 500s, carries the headers. Two routers follow: `build_v1_router()` for REST and `build_v1_ws_router()` for WebSockets. The static UI mount comes last on purpose: a mount at `/` would swallow any route registered after it.

The REST and WS routers are separate because `require_auth` depends on an HTTP `Request`. WebSocket endpoints instead call `verify_ws_token` from `src/api/security.py` during their handshake.

### Route inventory

| Prefix | Module | Endpoints |
|---|---|---|
| `/health` | `src/api/routes/health.py` | `GET /health`, unauthenticated, sidecar + storage reachability |
| (none) | `src/api/routes/overview.py` | `GET /api/v1/overview`: component cards, asset totals, latest traces; stats failures degrade to warnings |
| `/collections` | `src/api/routes/collections.py` | list and per-collection stats |
| `/documents` | `src/api/routes/documents.py` | list with collection/keyword filters; detail by `source_path` (`{document_id:path}`) |
| `/images` | `src/api/routes/images.py` | image index records and raw image bytes |
| `/traces` | `src/api/routes/traces.py` | trace list (type/keyword/source filters) and detail with waterfall timings |
| `/ingestion` | `src/api/routes/ingestion.py` | `POST /ingestion/uploads`, `POST /ingestions` (202), plus a delete router for `DELETE /documents/{id}` |
| (none) | `src/api/routes/evaluations.py` | `POST /api/v1/evaluations` (202) |
| `/tasks` | `src/api/routes/tasks.py` | list, snapshot, `WS /tasks/{task_id}/events` |
| `/chat` | `src/api/routes/chat.py` | capabilities, session REST, `WS /chat` |
| `/search` | `src/api/routes/search.py` | playground capabilities, `POST /search`, `WS /search/ws` |

Full request/response shapes live in [REST endpoints](api--rest-endpoints).

### Trace waterfall ordering

`src/api/routes/traces.py` defines the canonical stage order for the waterfall view: ingestion traces use `_INGEST_STAGES` (load, split, transform, embed, store, upsert) while query traces list known retrieval stages (`query_processing`, dense, sparse, fusion, hybrid, rerank) first and append any other non-zero stage in record order. Detail responses cap stages at 200 and report `returned_stage_count` / `omitted_stage_count`, a bounded-return change from the trace performance work.

### Playground semantics

`src/api/routes/search.py` reuses `SearchService` unchanged. Disabled modes are rejected with 403 (`AGENTIC_DISABLED` / `DEEP_DISABLED`) before anything reaches a sidecar; a retrieval that executes but fails (sidecar unreachable, tool error) returns 200 with `is_error: true` instead. The deep-progress WebSocket is additionally gated on `api.deep_progress_stream` (default false) and capped at 4 concurrent connections.

## Integration points

- Service layer: `src/observability/dashboard/services/` (data, traces, search, config, evaluation, chat retrievers). Routes hold no business logic.
- Storage: health and stats probes go through the container's `sidecar_health()` / `storage_health()`.
- Static frontend: `resolve_static_dir` anchors `api.static_dir` to the project root and fails fast if `index.html` is missing while `serve_ui` is on. Build the frontend with `(cd frontend && npm run build)` first.
- Process entry: `scripts/start_api.py` loads settings, applies `--serve-ui` / `--force` / `--manage-sidecar`, and runs uvicorn. See [CLI](applications--cli).

## Entry points for modification

| Change | Start here |
|---|---|
| New endpoint | module under `src/api/routes/`, register in `src/api/routes/__init__.py`, schema under `src/api/schemas/` |
| Error shape | `src/api/errors.py` |
| Auth | `src/api/security.py` (pure functions shared by REST and WS) |
| Task kinds | `src/api/tasks.py` + the submitting route |
| Static hosting rules | `src/api/static.py` |

## Key source files

| File | Role |
|---|---|
| `src/api/app.py` | Factory and middleware order |
| `src/api/deps.py` | Container and auth dependency |
| `src/api/security.py` | Token normalization, constant-time compare, WS token check |
| `src/api/routes/__init__.py` | Router aggregation, 401/422 response models |
| `src/api/routes/traces.py` | Stage ordering and detail bounds |
| `src/api/routes/search.py` | Playground REST + deep progress WS |
| `src/api/schemas/` | Pydantic models for every resource |
