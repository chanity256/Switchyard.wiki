# Mode router

The `auto` retrieval mode: a decision model looks at the (rewritten) question and picks one of the three retrieval tiers — hybrid, agentic fast, agentic deep — before the engine retrieves. Implemented as a pluggable HTTP-backed component in `src/libs/mode_router/`, frozen in `docs/frozen/15_MODE_ROUTER_SPEC_frozen.md`.

Active contributors: chanity256

## Purpose

Retrieval modes trade speed against depth: hybrid is fastest and answers concept questions from the index; agentic fast scans local files verbatim; agentic deep reads and combines many documents and is the slowest and most expensive. Forcing users to pick correctly is bad UX; heuristics misroute. The mode router sends the query to a small decision model (Clef on Cloudflare Workers AI for the first backend) that returns a choice plus confidence. Design constraints from the spec: the main venv must not load any decision model locally (HTTP-only, same red-line shape as the sidecars), routing must never break a session (every failure falls back), and longdoc is excluded from auto entirely.

## Directory layout

- `src/libs/mode_router/` — the pluggable router: abstract base, System One request/response contract, Cloudflare backend, factory.
- `src/core/chat/retriever.py` — the `ModeRouter` protocol and `RoutingDecision` (core holds no implementation, per the layering guard).
- `src/api/chat_wiring.py` — candidate-set computation and the shared router instance.
- `scripts/eval_mode_router.py` — offline accuracy evaluation of the routing wording against the labeled set.

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `ModeRouter` protocol | `src/core/chat/retriever.py` | `decide(query, candidates) -> RoutingDecision` |
| `RoutingDecision` | `src/core/chat/retriever.py` | mode + optional confidence + probabilities |
| `BaseModeRouter` | `src/libs/mode_router/base_mode_router.py` | template: candidates check, numeric validation, low-confidence gate |
| `ModeRouterError` | `src/libs/mode_router/base_mode_router.py` | typed failure: `timeout` / `unreachable` / `invalid_output` / `low_confidence` / `error` |
| `routing_question` | `src/libs/mode_router/routing_question.py` | the choice-question wording (zh/en), single source shared with the eval script |
| `CloudflareWorkersAIRouter` | `src/libs/mode_router/system_one_router.py` | Clef over Workers AI, lazy reused `httpx.Client` |
| `create_mode_router` | `src/libs/mode_router/mode_router_factory.py` | config-driven assembly; `enabled=false` returns None (zero load) |

## How it works

```mermaid
sequenceDiagram
    participant E as ChatEngine._route
    participant W as ChatServices (wiring)
    participant R as CloudflareWorkersAIRouter
    participant C as Workers AI (Clef)
    E->>W: candidates (computed once, injected)
    E->>R: decide(rewritten query, candidates)
    R->>C: POST choice question (state = query)
    C-->>R: answers.retrieval_mode {choice, confidence, probabilities}
    R-->>E: RoutingDecision (or ModeRouterError)
    E->>E: re-check choice in candidates, else fallback
    E->>E: trace record_stage("mode_routing", ...) without tokens
```

1. **Candidate set (MR3 D4).** `ChatServices._auto_candidates()` computes registered retrievers intersected with what the gates allow: agentic off → only `hybrid`; `allow_deep=false` → drop `agentic_deep`. The engine never derives candidates itself, and `auto_fallback` must be inside the set. This is the same formula `compute_capabilities` uses to advertise `auto_routing`, so the selector and the engine cannot disagree.
2. **Timing (D5).** Routing happens after query rewriting, so the decision model sees the decontextualized question. The engine emits a `status{stage: "routing"}` frame first because the synchronous decision call can block up to `timeout_s` (default 3 s).
3. **The decision request (§3.6).** A System One `choice` question: `state` is the query, `questions.retrieval_mode` carries instructions and criteria keyed exactly by the candidate set. The zh wording (default) describes the three tiers by question shape — e.g. hybrid covers "explain a concept or fact that one or two paragraphs answer", agentic fast covers "needs a literal scan of local files", agentic deep covers "needs reading and combining many files". This is the v2 wording; the v1 wording (only "is it ingested?") measured 46.7–63.3% baseline accuracy and was abandoned.
4. **Validation in `BaseModeRouter.decide`.** The choice must be in `candidates` (`invalid_output` otherwise); confidence and probabilities must be numbers when present; `min_confidence` set and confidence below it → `low_confidence`. The backend subclass only implements `_answers` (one request + unpacking), so all backends validate identically.
5. **Engine-side re-check.** `_route` in `src/core/chat/engine.py` does not trust the router: it re-verifies the decision is in the candidates, records `ModeRouterError.reason` as `fallback_reason` (any other exception becomes `error`), and falls back to `mode_router.fallback_retrieval` (only the three real tiers are legal, per D10). Every outcome is recorded in the trace's `mode_routing` stage — backend, model, confidence, probabilities, input tokens, elapsed ms — with the API token and account id deliberately excluded (spec §8 privacy note).
6. **Session continuity.** No routing failure ever interrupts a turn; the fallback mode is used and the result frame reports the actual mode used in `retrieval`, with a `routing` block present only on auto turns (additive fields).

### Operational notes

- The router instance is shared across turns (`ChatServices` holds one lazily-created instance) because reusing the `httpx` connection cut decision p50 from roughly 1 s to 0.35 s in MR0.2 measurements. `decide` is thread-safe; `last_input_tokens` is diagnostic and may race.
- Configuration lives in the `mode_router` section of `config/settings.yaml` (`src/core/settings.py::ModeRouterSettings`): `enabled` (default false, zero load), `backend` (`cloudflare_workers_ai`; `typesafe` and `openai_compatible` arrive with MR6/MR7), `model` (default `clef-flash`), `account_id`/`api_token` resolved from `${ENV}` references (missing env with `enabled=true` fails fast), `timeout_s`, `min_confidence`, `fallback_retrieval`.
- Frontend visibility: the Auto option appears in the mode selector only when `auto_routing` is true; fallback reasons map to human-readable labels in `frontend/lib/chat/modes.ts`.

## Integration points

- Where routing runs inside a turn: [index.md](features--chat-modes) (mode-resolution flow).
- The three candidate modes: [../agentic-search.md](features--agentic-search) and [../../systems/query-engine.md](systems--query-engine).
- The `status{stage: "routing"}` frame and WS transport: [../../applications/web-ui/](../../applications/web-ui/).

## Entry points for modification

- Wording changes: `src/libs/mode_router/routing_question.py` only — the runtime and `scripts/eval_mode_router.py` share it, and spec D2 requires re-running the labeled-set baseline with any wording change.
- New backend: subclass `BaseModeRouter` implementing `_answers`, register in `src/libs/mode_router/mode_router_factory.py` and `ModeRouterSettings` (new backends are fail-fast rejected until delivered per spec).
- Routing behavior (candidates, fallback, trace): `src/api/chat_wiring.py` and `_route` in `src/core/chat/engine.py`; read `docs/frozen/15_MODE_ROUTER_SPEC_frozen.md` first — the read-guard hook requires it.

## Key source files

| File | Purpose |
|---|---|
| `src/libs/mode_router/base_mode_router.py` | `decide` template, error taxonomy, confidence gate |
| `src/libs/mode_router/routing_question.py` | choice-question wording, single source |
| `src/libs/mode_router/system_one_router.py` | System One contract + Cloudflare Workers AI backend |
| `src/libs/mode_router/mode_router_factory.py` | config-driven assembly |
| `src/api/chat_wiring.py` | candidate computation, shared router instance |
| `scripts/eval_mode_router.py` | wording accuracy evaluation |
