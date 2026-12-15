# Security

Switchyard is a local-first service that hands file contents to LLMs, so its security posture is mostly about two things: keeping the API and sidecars off the public network, and constraining what the agentic search sidecar is allowed to read before its LLM sees anything.

Active contributors: chanity256

## Purpose

Document the actual trust boundaries — where tokens are checked, what the loopback binding guarantees, how path access is gated, and where the boundaries deliberately stop (agentic answers, uploaded files going to a third-party LLM).

## API authentication: `RAG_API_TOKEN`

Web UI backend auth lives in `src/api/security.py`, pure functions shared by the FastAPI dependency (`deps.require_auth`) and WebSocket endpoints:

- `normalize_token` treats empty strings and unresolved `${ENV}` placeholders as "not configured" — an unresolved placeholder would otherwise become a publicly known token.
- `token_matches` uses `hmac.compare_digest` (constant-time), comparing UTF-8 bytes to avoid `TypeError` on non-ASCII input.
- `validate_api_binding` fail-fasts at startup: binding to a non-loopback host without a configured token raises `ConfigError`. So either you bind to 127.0.0.1 (no token needed) or you must set `RAG_API_TOKEN`.
- WebSocket handshakes accept `?token=` query param or `Authorization: Bearer`; with no token configured (loopback-only) they pass through.

`/health` is exempt from auth so process supervisors and the sidecar manager can probe liveness without credentials.

## Sidecar tokens and loopback binding

Each sidecar (sirchmunk `:8584`, pageindex `:8585`, ocr `:8586`) is a separate process with its own venv, bound to loopback only and guarded by its own Bearer token (`SIRCHMUNK_API_TOKEN`, pageindex and ocr equivalents). The main process sends the matching token from its environment; requests to sidecar admin endpoints without it get 401.

Consequence worth knowing: `scripts/start_api.py --manage-sidecar` probes sidecar health *before* it has a reason to attach a token in some paths, so 401/500 lines in startup logs are expected noise, not failures (see `../background/pitfalls.md`).

Token separation is deliberate: `RAG_API_TOKEN` guards the Web UI/MCP-facing surface; sidecar tokens guard the internal service mesh. Neither implies the other, and sidecar env vars come from `.env-sirchmunk` / `.env-pageindex` / `.env-ocr` files that are *not* auto-loaded — you export them in the shell first.

## PathGuard: client-side path whitelisting

The core trust fact (documented in `docs/frozen/03_SIRCHMUNK_INTEGRATION_SPEC_frozen.md` §4.4): sirchmunk's own ReAct tool `file_read` can read **any absolute path** the LLM asks for, and `SIRCHMUNK_ALLOWED_PATHS` in the sidecar only protects its FastAPI file-browsing endpoints, not `POST /api/v1/search`. So the allowlist is enforced on our side.

`src/libs/agentic_search/path_guard.py` implements two layers:

1. **Pre-call validation** — request paths are checked against `agentic_search.allowed_roots` (realpath-normalized, symlink-escape rejected) and `denied_substrings` (`.env`, `.git`, `data/db`, key directories). Any violation raises `ToolInvalidParams` (JSON-RPC `-32602`) and the request is never sent — fail-closed.
2. **Post-call evidence filtering** — returned `evidences[].file_or_url` and `cluster.search_results` entries outside the allowlist are dropped, so evidence smuggled back via `file_read` still leaks nothing.

Full mechanics: `features/agentic-search.md`.

## Collection isolation is scoping, not a security boundary

The AC series (`docs/frozen/18_AGENTIC_COLLECTION_ISOLATION_SPEC_frozen.md`) narrows where a collection-scoped search *starts* and which files can be cited, but its own privacy note says it plainly: this is not a hard boundary. The sidecar's `file_read` can still read paths outside the delimited set (especially in DEEP mode), the read content goes to the sidecar's LLM, and the agentic **answer text** is never path-filtered. Treat agentic answers as untrusted input — prompt injection in corpus content can steer the agent's reads. For heavy DEEP usage, run the sidecar under a restricted user or container.

## `data/uploads` privacy note

By default (`./data/uploads` in `allowed_roots`, per the AR series decision D2), every file uploaded through the Web UI enters the agentic search scope — which means its content can be sent by the sidecar to the sidecar's configured LLM, a third-party service. If you only want uploads in the local vector/BM25 indexes, remove `./data/uploads` from `allowed_roots`; with `agentic_search.enabled: false` nothing leaves the machine.

## MCP stdout discipline

`src/mcp_server/` serves JSON-RPC over stdio, so stdout carries protocol messages only — all logging goes to stderr. This is not cosmetic: a stray `print` on stdout corrupts the client's parser. E2E tests assert line-by-line that no extra output appears after tool calls, and `scripts/check_redlines.py` enforces the related static rules.

## Offline tests as supply-chain hygiene

The CI-equivalent pytest invocation runs with `--disable-socket --allow-unix-socket --allow-hosts=127.0.0.1,localhost,::1` (plus `NO_PROXY='*'` so a local system proxy can't tunnel out). Unit/integration tests inject fakes (`httpx.MockTransport`, fake LLM/embedding backends) instead of touching real services; real-model and sidecar smoke tests sit behind `RAG_LLM_INTEGRATION` / `RAG_E2E_INTEGRATION` / `RAG_AGENTIC_INTEGRATION` gates. Default suite = zero network, so no test can exfiltrate anything or drift with live services.

## Key source files

| File | Role |
|---|---|
| `src/api/security.py` | token normalization, loopback gating, constant-time compare, WS auth |
| `src/mcp_server/tools/agentic_search.py` | MCP tool layer: PathGuard pre/post enforcement, `-32602` on violation |
| `src/libs/agentic_search/path_guard.py` | allowlist/denylist/symlink checks |
| `src/libs/agentic_search/collection_paths.py` | collection → delimited path set |
| `scripts/sidecar_manager.py` | sidecar process hosting, loopback binding |

## Related pages

- PathGuard mechanics in detail: `features/agentic-search.md`
- Process boundaries: `overview/architecture.md`
- Red lines summary: `how-to-contribute/patterns-and-conventions.md`
