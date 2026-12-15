# Chat and retrieval modes

The Web UI home page: multi-turn chat over the knowledge base, with a retrieval mode selector (hybrid, agentic fast, agentic deep, longdoc, plus auto routing) and streaming answers with numbered citations over a WebSocket protocol.

Active contributors: chanity256

## Purpose

Chat is the primary interface of Switchyard. Each turn takes a user question, optionally rewrites it against conversation history, retrieves evidence in one of five modes, and streams a grounded answer back. The engine (`src/core/chat/engine.py`) is deliberately transport-free: it yields plain frame dictionaries, so the same turn pipeline serves the WebSocket endpoint and tests alike. Retrieval itself is injected as a protocol — `src/core/chat/` holds no retriever implementation and never imports the query engine, sidecars, or observability code.

## Directory layout

- `src/core/chat/` — the turn engine and its protocol: `engine.py`, `retriever.py`, `context.py`, `history.py`, `session_store.py`, `progress.py`, `prompts.py`, `answer_generator.py`.
- `src/api/routes/chat.py` — `WS /api/v1/chat` endpoint plus session REST and `GET /chat/capabilities`.
- `src/api/chat_wiring.py` — `ChatServices` assembly (lazy singletons, per-turn engines) and `compute_capabilities`.
- `src/api/schemas/chat.py` — Pydantic models for upstream frames and REST responses (`extra="forbid"`, so misspelled frame fields are rejected, not ignored).
- `src/observability/dashboard/services/chat_retrievers.py` — retriever adapters bridging the engine protocol to hybrid search, the sirchmunk tool, and the PageIndex backend.
- `frontend/components/chat/` — chat UI (composer, message list, mode selector, sources panel, search log panel).
- `frontend/lib/chat/` — WS client, frame normalization, mode logic, reducer.

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `ChatEngine` | `src/core/chat/engine.py` | runs one turn; a generator of frame dicts, exactly one terminal frame |
| `ChatRetriever` protocol | `src/core/chat/retriever.py` | sync `retrieve(query, collection, top_k, trace, on_log)`; also defines mode constants and `ModeRouter` |
| `ChatRetrievalResult` | `src/core/chat/retriever.py` | results, citations, optional passthrough `answer`, metadata |
| `SessionStore` | `src/core/chat/session_store.py` | SQLite sessions and messages (`data/db/chat_sessions.db`) |
| `ContextProcessor` | `src/core/chat/context.py` | history relevance filter + query rewrite, both fail-open |
| `build_history` | `src/core/chat/history.py` | turn-based trimming under `max_turns` and token budgets |
| `AnswerGenerator` | `src/core/chat/answer_generator.py` | numbered context + `[n]` cited streaming answers |
| `SearchLogFramer` | `src/core/chat/progress.py` | sidecar log events → `search_log` frames, 0.5 s dedup window |
| `ChatServices` | `src/api/chat_wiring.py` | lazy session store / retrievers / mode router; new engine per turn |
| `compute_capabilities` | `src/api/chat_wiring.py` | what `GET /chat/capabilities` reports |

## How it works

### Turn lifecycle

1. The WS endpoint validates and acquires a connection slot (`chat.max_connections`, default 100). The client sends exactly one `user_message` frame; any other frame mid-turn is a protocol violation (error frame, then close 1008).
2. `ChatServices.new_engine()` builds a fresh `ChatEngine` and LLM **per turn** (cheap constructors; the shared `llm.last_usage` field would otherwise race between concurrent turns). Retrievers and the session store are shared singletons.
3. `run_turn` validates arguments up front — unknown retrieval mode, `auto` without an injected router, missing session id, non-positive `top_k` all fail before the first frame is streamed.
4. On a new session the store creates one (title = first 40 characters of the message) and emits a `session` frame; the user message is appended.
5. History preparation: `build_history` keeps the most recent complete user/assistant turns within `history_max_turns` (10) and estimated tokens (`history_max_tokens`, 32000, ~3.5 chars/token). An optional LLM relevance filter drops off-topic turns — fail-open, failures keep all history.
6. Optional query rewrite against that history (fail-open, falls back to the original question).
7. Mode resolution (below), then retrieval with transient-error retry (`pipeline_max_retries`), then generation, then finalize: the assistant message (content, sources, metadata) is persisted, one query trace is recorded and persisted, and exactly one terminal frame — `result` or `error` — is emitted.

```mermaid
flowchart TD
    A[user_message frame] --> B{retrieval parameter}
    B -- explicit mode --> R[use that mode]
    B -- auto --> C{mode router injected and candidates non-empty?}
    C -- no --> E[error frame, turn never starts]
    C -- yes --> D[rewrite query against history]
    D --> F[router decide on rewritten query]
    F --> G{decided mode in candidate set?}
    G -- yes --> H[use decided mode]
    G -- no / error / low confidence --> I[fallback_retrieval from config]
    R --> J[retrieve with retry]
    H --> J
    I --> J
    J --> K{results non-empty?}
    K -- yes --> L[stream cited answer or sidecar passthrough]
    K -- no --> M[fixed not-found message, no LLM call]
    L & M --> N[finalize: persist message + trace, result frame]
```

### The five retrieval modes

`RETRIEVAL_MODES` in `src/core/chat/retriever.py` holds four real modes; `auto` is a fifth request value that resolves to one of the three non-longdoc modes before retrieval (longdoc is excluded from auto candidates and fallback by design, PI5 D10).

| Mode | Retriever | What it does | Registered when |
|---|---|---|---|
| `hybrid` | `HybridChatRetriever` | dense + BM25 + RRF via `QueryService` | always |
| `agentic_fast` | `AgenticChatRetriever(mode="FAST")` | sirchmunk sidecar lexical scan | `agentic_search.enabled` |
| `agentic_deep` | `AgenticChatRetriever(mode="DEEP")` | multi-hop sidecar exploration | enabled, but gated again at call time by `allow_deep` |
| `longdoc` | `TreeChatRetriever` | PageIndex tree walk with section/page/line evidence | `tree_search.enabled` |
| `auto` | none | decision model picks among `hybrid` / `agentic_fast` / `agentic_deep` | mode router enabled **and** candidate set non-empty |

The adapters live in `src/observability/dashboard/services/chat_retrievers.py`: hybrid calls the query service directly; agentic wraps the MCP `AgenticSearchTool`, restores typed errors so the engine's classification and retry logic work, and forwards `collection` for scoping; longdoc re-filters evidence through PathGuard and the collection path set on the caller side (it never trusts the sidecar's filtering), and returns plain results so the answer goes through `AnswerGenerator`.

### Cited, grounded answers

For hybrid and longdoc, `AnswerGenerator` truncates results to `max_context_chunks` (8), generates citations whose ids match the numbered context blocks exactly, and streams the answer with `[n]` markers. Empty retrieval short-circuits to a fixed not-found message without calling the LLM. Agentic modes return the sidecar's own answer as `ChatRetrievalResult.answer` — the engine sends it as a single `stream` frame (method `sidecar_passthrough`) and uses the returned citations verbatim. The result frame reports the `method` (`llm_stream`, `sidecar_passthrough`, `pure_chat`), groundedness, chunk count, and token usage. If retrieval fails with a non-transient error, `chat.fallback_to_chat_only` (default `false`) decides between an error frame and an ungrounded pure-chat turn.

### Streaming, progress, and cancellation

The WS protocol is one connection per message: open, one `user_message`, downstream frames until `result`/`error`, close. Downstream frames: `session`, `status` (stages `rewriting`, `routing`, `retrieving`, `generating`, `retrying`), `search_log`, `search_complete`, `search_error`, `stream`, `sources`, `result`, `error`.

When `chat.agentic_progress_stream` is on and the retriever accepts an `on_log` callback (agentic modes only), the engine runs retrieval in a worker thread, polls its event queue every 50 ms, and converts sidecar log events into `search_log` frames via `SearchLogFramer`, dropping duplicates within a 0.5 s window. The same framer serves the Playground deep-search stream.

`cancel` frames (or client disconnect) set a `threading.Event` the engine checks between stages and between stream chunks; a cancelled turn still finalizes — the partial answer is persisted and a `result{cancelled: true}` frame is sent. A blocking HTTP retrieval cannot be interrupted, so the worker thread is abandoned as a daemon.

### Capabilities and the frontend mode selector

`GET /api/v1/chat/capabilities` (built by `compute_capabilities` in `src/api/chat_wiring.py`) reports `enabled`, `retrievals`, `default_retrieval`, `auto_routing`, `agentic_enabled`, `allow_deep`, `progress_stream`, `longdoc_enabled`, and `max_connections`. The auto candidate set and the advertised list share one source of truth: registered retrievers intersected with what the gates allow (`allow_deep=false` hides DEEP from candidates rather than letting the user hit a runtime error).

On the frontend, `buildModeOptions` in `frontend/lib/chat/modes.ts` turns capabilities into selector options: Auto appears only when `auto_routing` is true; DEEP stays visible but disabled with a reason tooltip when `allow_deep` is false; longdoc appears independently of the agentic sidecar. Before capabilities load, only hybrid is offered. `frontend/components/chat/ModeSelector.tsx` renders them as a radiogroup with per-mode colors from `docs/frozen/11_CHAT_MODE_COLORS_SPEC_frozen.md`: violet for auto, amber for hybrid, emerald for agentic fast, sky for agentic deep, rose for longdoc — pale background plus dark tone in light mode, translucent plus bright in dark mode, written as literal Tailwind class strings so the JIT picks them up. `frontend/lib/chat/client.ts` implements the one-connection-per-message client with cancel support, and `reducer.ts` folds frames into UI state.

## Integration points

- Hybrid retrieval internals: [../../systems/query-engine.md](systems--query-engine).
- Agentic sidecar, PathGuard, and collection isolation: [../agentic-search.md](features--agentic-search).
- Longdoc tree retrieval and index sync: [../longdoc-tree-search.md](features--longdoc-tree-search).
- Auto mode routing: [mode-router.md](features--chat-modes--mode-router).
- WS transport details and the Web UI architecture: [../../applications/web-ui/](../../applications/web-ui/).
- Sidecar processes, ports, and env files: [../../applications/sidecars.md](applications--sidecars).
- Trace persistence for each turn goes through `src/core/trace/persist.py`; the `mode_routing` and `chat_generation` stages are what the Query Traces page renders.

## Entry points for modification

- Turn behavior (stages, retry, fallback, frame shapes): `src/core/chat/engine.py`. The engine must stay transport- and implementation-free — retrievers arrive via the protocol in `src/core/chat/retriever.py`.
- New retrieval mode: register an adapter in `build_chat_retrievers` (`src/observability/dashboard/services/chat_retrievers.py`), add it to `RETRIEVAL_MODES` and `CHAT_RETRIEVAL_MODES` in `src/core/settings.py`, and update capabilities and the frontend mode logic.
- WS protocol changes: `src/api/schemas/chat.py` (frames are `extra="forbid"`) and `src/api/routes/chat.py`; spec §4.7 of `docs/frozen/06_WEBUI_CHAT_SPEC_frozen.md` is authoritative.
- Prompt wording: `config/prompts/chat_answer.txt`, `chat_relevance.txt`, `chat_rewrite.txt` (loaded by `src/core/chat/prompts.py`, anchored to the repo root).

## Key source files

| File | Purpose |
|---|---|
| `src/core/chat/engine.py` | turn orchestration, error classification, auto routing, finalize |
| `src/core/chat/retriever.py` | retriever/router protocols and mode constants |
| `src/core/chat/answer_generator.py` | numbered-context cited answers, empty-result short circuit |
| `src/core/chat/context.py` | fail-open history filter and query rewrite |
| `src/core/chat/history.py` | pure turn-trimming functions |
| `src/core/chat/session_store.py` | SQLite session/message persistence |
| `src/core/chat/progress.py` | `search_log` framing with dedup |
| `src/api/routes/chat.py` | WS endpoint, origin/token checks, connection limiter |
| `src/api/chat_wiring.py` | lazy assembly, per-turn engines, capabilities |
| `src/observability/dashboard/services/chat_retrievers.py` | mode adapters |
| `frontend/lib/chat/modes.ts` | capability → selector options |
| `frontend/components/chat/ModeSelector.tsx` | mode radiogroup with per-mode colors |
