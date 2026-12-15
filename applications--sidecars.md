# Sidecars

Active contributors: chanity256

Three helper processes run outside the main venv, each serving one capability that needs its own dependency stack: agentic search, longdoc tree retrieval, and OCR for scanned PDFs. They are HTTP servers bound to loopback only, authenticated with Bearer tokens, and normally started and torn down by `scripts/start_api.py --manage-sidecar` via `scripts/sidecar_manager.py`.

## Directory layout

```
scripts/
├── sidecar_manager.py     # registry + orchestration (probe, start, stop)
├── sirchmunk/             # agentic search sidecar (:8584)
│   ├── start_sidecar.sh
│   ├── setup_venv.sh
│   ├── env.example
│   └── ...                # experiment/benchmark harnesses (ke2_*, sx*, rg_*)
├── pageindex/             # longdoc tree retrieval sidecar (:8585)
│   ├── start_sidecar.sh
│   ├── server.py
│   ├── tree_loop.py / tree_store.py / heading_index.py
│   └── env.example
└── ocr/                   # PaddleOCR sidecar (:8586)
    ├── start_sidecar.sh
    ├── server.py
    ├── paddle_adapter.py
    └── env.example
```

## The three sidecars

| Sidecar | Port | Directory | Config path | Purpose |
|---|---|---|---|---|
| sirchmunk | 8584 | `scripts/sirchmunk/` | `agentic_search` | Indexless agentic search (grep-based recall + LLM multi-hop); see [Agentic search](features--agentic-search) |
| pageindex | 8585 | `scripts/pageindex/` | `tree_search` | Longdoc tree retrieval over markdown/PDF trees; see [Longdoc tree search](features--longdoc-tree-search) |
| ocr | 8586 | `scripts/ocr/` | `ingestion.ocr` | Per-page PaddleOCR fallback for scanned PDFs; see [OCR fallback](features--ocr-fallback) |

Each sidecar has its own virtualenv (`.venv-sirchmunk`, `.venv-pageindex`, `.venv-ocr`, created by the per-directory `setup_venv.sh`), its own env file (`.env-sirchmunk`, `.env-pageindex`, `.env-ocr`, sourced by `start_sidecar.sh` via `set -a`), and its own token (`SIRCHMUNK_API_TOKEN`, `PAGEINDEX_API_TOKEN`, `OCR_API_TOKEN`). Ports come from `*_PORT` env overrides and must match the `base_url` in `config/settings.yaml`. All bind loopback only.

## How the manager works

`scripts/sidecar_manager.py` holds a registry of frozen `SidecarSpec` entries (`SIRCHMUNK`, `PAGEINDEX`, `OCR` in tuple `REGISTRY`) — name, settings path, probe path, startup script, and a failure hint. The orchestration functions:

- **Probe** — `sidecar_healthy()` hits the spec's status path (`/api/v1/search/status` for sirchmunk, `/api/v1/status` for the others); any HTTP response counts as alive, including the 401/500 you see when probing without a token. An already-running sidecar is reused, not restarted.
- **Start** — `ensure_managed()` skips sidecars whose config section has `enabled=false`, then launches `bash scripts/<dir>/start_sidecar.sh` with `start_new_session=True` so the whole process group (including pre-exec preflight children) can be reaped, and waits up to 60 s for health. Startup failures or timeouts degrade to "main service only" with a hint; they never block the API from starting.
- **Teardown** — `stop_managed()` stops the list in reverse registration order (ocr → pageindex → sirchmunk), sending SIGTERM to the process group and escalating to SIGKILL after 10 s. `start_api.py` runs this on exit, so Ctrl-C in the hosting terminal reclaims everything; killing the window or `kill -9` leaves orphans (fallback: `lsof -ti :8600 -ti :8584 -ti :8585 -ti :8586 | xargs kill`).
- **Subset selection** — `scripts/start_api.py --sidecars sirchmunk,pageindex` restricts management to the named entries; the default is every enabled sidecar.

Details and decisions (D1–D9) live in `docs/frozen/22_MULTI_SIDECAR_MANAGEMENT_SPEC_frozen.md`; the original single-sidecar contract is `docs/frozen/09_WEBUI_SIDECAR_SPEC_frozen.md`.

## The HTTP-client red line

The main venv never imports `sirchmunk`, the pageindex library, or `paddleocr`/`paddle`/`pypdfium2`. All three capabilities are reached over HTTP through thin clients in `src/libs/` — `src/libs/agentic_search/http_backend.py`, the tree_search HTTP backend, and `src/libs/ocr/` — which is the same factory pattern as every other pluggable backend (see [Pluggable libs](systems--pluggable-libs)). The reason is dependency isolation: sirchmunk and Paddle pull in heavy, version-sensitive stacks that would destabilize the main venv, and the split keeps model loading out of the main process entirely (the mode-router red line follows the same logic). `scripts/check_redlines.py` statically enforces the import ban, and MCP's `agentic_search` tool and the query engine's third route both go through the HTTP backend only.

## Integration points

- Enabled/URL/token wiring: `config/settings.yaml` sections `agentic_search`, `tree_search`, `ingestion.ocr` (validated by `src/core/settings.py`).
- Startup runbook: [Getting started](overview--getting-started) shows the env-export + `python scripts/start_api.py --serve-ui --force --manage-sidecar` sequence.
- Health checks: `curl http://127.0.0.1:8600/health` for the main API (no auth); sidecar status endpoints require the matching Bearer token.

## Entry points for modification

- Registry or lifecycle changes: `scripts/sidecar_manager.py`, gated by `docs/frozen/22_MULTI_SIDECAR_MANAGEMENT_SPEC_frozen.md`; unit tests live in `tests/unit/test_sidecar_manager.py` and `tests/unit/test_start_api_sidecar.py`.
- Sidecar internals: `scripts/<dir>/server.py` and adapters; each capability's frozen spec (SX/PI/OCR series) documents its contracts.
- Re-running knowledge-evolution experiments: `scripts/sirchmunk/evolve_launcher.py` per `docs/frozen/13_SIRCHMUNK_KNOWLEDGE_EVOLUTION_SPEC_frozen.md`.
