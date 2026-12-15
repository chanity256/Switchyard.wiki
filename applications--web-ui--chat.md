# Chat

Active contributors: chanity256

## Purpose

Chat is the home page of the Web UI and its most stateful feature: multi-turn, cited answers over hybrid, agentic, or longdoc retrieval, streamed token by token over one WebSocket per message. The backend half lives in `src/api/routes/chat.py` plus `src/api/chat_wiring.py`; the engine itself lives in `src/core/chat/` and is covered by the frozen spec `docs/frozen/06_WEBUI_CHAT_SPEC_frozen.md` (WC5–WC8).

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `WS /api/v1/chat` | `src/api/routes/chat.py` | Frame protocol, connection limiter, worker-thread bridge |
| `ChatServices` | `src/api/chat_wiring.py` | Session store, retriever map, per-turn engine factory, shared mode router |
| `compute_capabilities` | `src/api/chat_wiring.py` | Payload for `GET /chat/capabilities` |
| `SessionStore` | `src/core/chat/` | SQLite two-table session/message persistence |
| `ChatEngine` | `src/core/chat/` | Multi-turn orchestration: trim, topic filter, rewrite, retrieve, generate |
| `openChatTurn` | `frontend/lib/chat/client.ts` | Frontend one-connection-per-message client |

## How it works

### WebSocket protocol

The protocol is deliberately simple: one connection per message. After the handshake the client sends a single `user_message` frame; the server streams downstream frames until a terminal `result` or `error` frame, then closes. Frames follow the shared envelope from spec §4.7.

Real stream order observed in gated smoke tests: `session` → `status` → `search_complete` → `sources` → `status{generating}` → `stream` (token frames) → `result`.

Rules enforced in `src/api/routes/chat.py`:

- Auth at handshake via `verify_ws_token` (`?token=` or `Authorization` header). The socket is always accepted first, then rejected with an `error` frame and close code 1008, so the browser can see the reason.
- A `cancel` frame during a turn sets the engine's cancel event; the partial answer is persisted and returned as `result{cancelled: true}`. Client disconnect is equivalent to cancel, minus the terminal frame.
- Any other frame during an active turn is a protocol violation: the turn is aborted, `error{BAD_REQUEST}` is sent, and the socket closes with 1008.
- `_ConnectionLimiter` enforces `chat.max_connections`; a 30-second first-frame timeout prevents idle handshakes from squatting on slots.
- The engine is synchronous, so each turn runs in a worker thread and frames cross back to the event loop through an `asyncio.Queue`.

```mermaid
sequenceDiagram
  participant FE as frontend/lib/chat/client.ts
  participant WS as WS /api/v1/chat
  participant W as worker thread
  participant E as ChatEngine
  FE->>WS: handshake (+ ?token)
  WS->>FE: accept
  FE->>WS: user_message
  WS->>W: spawn turn
  W->>E: run(session, query, mode)
  E-->>W: session / status / search_complete / sources / stream frames
  W-->>WS: frames via asyncio.Queue
  WS-->>FE: relay frames
  FE->>WS: cancel (optional)
  W-->>WS: result{cancelled} or result
  WS-->>FE: terminal frame, close
```

### Per-turn engines

`ChatServices.new_engine()` builds a fresh LLM and `ChatEngine` for every turn. This is not waste: `ChatEngine` reads `llm.last_usage`, which is instance-level state, so sharing an engine across concurrent turns would cross-contaminate usage accounting. Expensive pieces, the retriever map and session store, are built once and reused. The mode router is also shared across turns because `decide` is thread-safe and reusing its HTTP connections measurably cuts latency.

### Capabilities

`GET /api/v1/chat/capabilities` reports what the mode selector may show: `retrievals` (hybrid, agentic_fast, agentic_deep when enabled, plus longdoc when tree search is on), `default_retrieval`, `auto_routing`, `allow_deep`, `progress_stream`, and `max_connections`. `compute_capabilities` in `src/api/chat_wiring.py` keeps one source of truth: the auto candidate set (registered retrievers intersected with config gates) is the same set the engine uses. Longdoc deliberately never enters the auto candidates; it only appears as an explicit option.

Retrieval-mode resolution details live in [Chat modes](features--chat-modes).

### Sessions

Session REST under `src/api/routes/chat.py`: list (newest first, paginated), detail with messages, and delete. `SessionStore` persists to SQLite at `chat.session_db`, anchored to the project root so the path does not follow the CWD. Every turn writes exactly one query trace tagged `metadata.routes="chat"`; see [Observability](systems--observability).

## Frontend stack

- `frontend/app/page.tsx` renders `ChatView` from `frontend/components/chat/ChatView.tsx`; the turn state machine lives in `frontend/lib/chat/reducer.ts`.
- `frontend/lib/chat/client.ts` implements the one-connection-per-message client, with injectable `WebSocket` for vitest.
- `frontend/lib/chat/normalize.ts` parses and drops unknown or malformed frames; `frontend/lib/chat/markdown.ts` closes unterminated code fences so a streaming answer never flickers as raw markdown.
- `frontend/components/chat/ModeSelector.tsx` renders retrieval modes with per-mode coloring; `SourcesPanel.tsx` shows citations with real scores from `CitationGenerator`; `SearchLogPanel.tsx` streams agentic progress logs.

## Integration points

- Retrievers are assembled in `src/observability/dashboard/services/chat_retrievers.py` (QueryService for hybrid, `AgenticSearchTool` for agentic); the sidecar boundary is described in [Sidecars](applications--sidecars).
- Answer generation uses `BaseLLM.chat_stream`, added for this feature; the fallback rule is strict: retrieval failure sends an `error` frame unless `chat.fallback_to_chat_only` is explicitly true, and then `result.grounded: false` marks the ungrounded answer.
- Trace stages `chat_history`, `chat_rewrite`, `chat_generation` appear in Query Traces.

## Entry points for modification

| Change | Start here |
|---|---|
| Frame protocol | `src/api/routes/chat.py` and `src/api/schemas/chat.py` |
| New retrieval mode | `src/api/chat_wiring.py` (`_ALL_MODES`, capability gates) plus the retriever wiring |
| Turn behavior | `src/core/chat/engine.py` |
| UI behavior | `frontend/components/chat/` and `frontend/lib/chat/` |

## Key source files

| File | Role |
|---|---|
| `src/api/routes/chat.py` | WS endpoint, limiter, session REST |
| `src/api/chat_wiring.py` | ChatServices, capabilities, per-turn engine factory |
| `src/core/chat/engine.py` | Multi-turn orchestration |
| `src/core/chat/session_store.py` | SQLite session persistence |
| `frontend/lib/chat/client.ts` | Browser WS client |
| `frontend/components/chat/ChatView.tsx` | Page-level chat component |
