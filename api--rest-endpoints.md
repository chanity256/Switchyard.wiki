# REST endpoint reference

Active contributors: chanity256

## Purpose

Complete inventory of the HTTP and WebSocket routes served by the FastAPI app built in `src/api/app.py`. All v1 routes live under the `/api/v1` prefix (`src/api/routes/__init__.py`); `/health` is mounted at the root. This page reflects the source as written — routes are not guessed.

## Key source files

| File | Role |
| --- | --- |
| `src/api/app.py` | App factory (`create_app`): middleware, routers, static UI mount |
| `src/api/security.py` | Token validation, binding guard, WS handshake auth |
| `src/api/routes/*.py` | One router per resource area |
| `src/api/schemas/` | Pydantic request/response models per area |
| `src/api/tasks.py` | `TaskManager` for background jobs (SQLite-backed) |
| `src/api/static.py` | Static hosting of `frontend/out/` |

## Auth

`src/api/security.py` enforces a simple rule: if `api.host` is not a loopback address, `RAG_API_TOKEN` must be configured or startup fails fast (`ConfigError`). A token is optional on loopback. HTTP routes require `Authorization: Bearer <token>` when a token is set (see `src/api/deps.py` `require_auth`); `/health` is exempt. WebSocket endpoints authenticate via `?token=` query param or Bearer header, and also check `Origin` when running tokenless on loopback so arbitrary web pages cannot connect.

## Endpoints

### Health (`src/api/routes/health.py`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | Liveness plus dependency reachability; no auth required |

### Overview (`src/api/routes/overview.py`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/v1/overview` | System overview stats for the dashboard home page |

### Collections (`src/api/routes/collections.py`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/v1/collections` | List collections with stats |
| GET | `/api/v1/collections/{name}` | Stats for one collection (404 if unknown) |

### Documents (`src/api/routes/documents.py`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/v1/documents` | Paginated list of ingested documents |
| GET | `/api/v1/documents/{document_id:path}` | One document with chunks and images; the id is the `source_path`, so clients must URL-encode it |

### Deletion (`src/api/routes/ingestion.py`, `delete_router`)

| Method | Path | Purpose |
| --- | --- | --- |
| DELETE | `/api/v1/documents/{document_id:path}?collection=...` | Delete a document across Chroma, BM25, image store, and ingestion history |

### Images (`src/api/routes/images.py`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/v1/images` | List image-index records, filterable by collection and doc hash |
| GET | `/api/v1/images/{image_id}` | Raw image bytes with stored MIME type |

### Ingestion (`src/api/routes/ingestion.py`)

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/v1/uploads` | Upload files (multipart field `files`), enforcing the size limit and filename guards; returns 201 |
| POST | `/api/v1/ingestions` | Submit an ingestion task for previously uploaded files; returns 202 with a task id, 409 if an overlapping task is already active |

### Search (`src/api/routes/search.py`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/v1/search/capabilities` | Which Playground modes (normal / fast / deep) are available |
| POST | `/api/v1/search` | Run retrieval in normal, fast (agentic), or deep mode; 403 when the mode is disabled by config |
| WS | `/api/v1/search/ws` | Streaming search with progress frames and a `cancel` upstream message |

### Chat (`src/api/routes/chat.py`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/v1/chat/capabilities` | Chat retrieval capabilities (mode availability, from `src/api/chat_wiring.py`) |
| GET | `/api/v1/chat/sessions` | Paginated chat sessions, newest first |
| GET | `/api/v1/chat/sessions/{session_id}` | One session with its messages |
| DELETE | `/api/v1/chat/sessions/{session_id}` | Delete a session and its messages |
| WS | `/api/v1/chat` | Multi-turn chat streaming (see below) |

### Evaluations (`src/api/routes/evaluations.py`)

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/v1/evaluations` | Submit an evaluation task; returns 202 with a task id, 422 for a missing explicit test set, 409 if a task is active |

### Tasks (`src/api/routes/tasks.py`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/v1/tasks` | Paginated task list, newest first |
| GET | `/api/v1/tasks/{task_id}` | Task snapshot — also the recovery path after a WS disconnect |
| WS | `/api/v1/tasks/{task_id}/events` | Live task events; unknown task gets one error frame then close 4404 |

### Traces (`src/api/routes/traces.py`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/v1/traces` | Paginated trace list, newest first |
| GET | `/api/v1/traces/{trace_id}` | One trace with stages and timings; detail stages are capped at the first 200 (see TP spec) |

## Background-task pattern

Long-running work (ingestion, evaluation) never blocks the request: the POST validates inputs, submits a closure to the `TaskManager` (`src/api/tasks.py`, SQLite at `api.tasks_db`), and returns 202 `TaskSubmitted` with a task id. Clients poll `GET /tasks/{task_id}` or subscribe to the task events WebSocket for progress and final result. Duplicate ingestion of the same files into the same collection is rejected with 409.

## WebSocket chat framing

The chat socket at `/api/v1/chat` (`src/api/routes/chat.py`, engine wiring in `src/api/chat_wiring.py`) speaks JSON text frames only. The client sends a `user_message` frame (with optional `session_id`, `retrieval`, `collection`, `top_k`) or a `cancel` frame; the server streams typed progress/answer frames back and closes the turn with an `error` frame (`{"type": "error", "code": ..., "message": ...}`) on failure. A first frame must arrive within a short timeout or the socket is rejected.

## Static UI

`src/api/static.py` mounts the built frontend (`frontend/out/`) on `/`, registered last so it cannot shadow API or WS routes. `/api/*` paths are always served by the API, everything else falls through to the static export with SPA fallback.
