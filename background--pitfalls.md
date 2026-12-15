# Pitfalls

Operational gotchas that have actually bitten during development, each verified against `AGENTS.md`, `README.md`, or the specs.

Active contributors: chanity256

## Purpose

Save yourself the debugging session. These are all documented behaviors, not bugs — but each one looks like a bug from the inside.

## Test and environment gotchas

- **Full pytest in the main worktree requires a clean `config/settings.yaml`.** Running the full suite with uncommitted settings changes can skew results; AGENTS.md says to restore uncommitted `settings.yaml` edits before running `pytest tests -q` in the main worktree. Work in a clean worktree for full runs.
- **`.env-*` files are not auto-loaded.** `scripts/start_api.py` only reads its own process environment. Before starting the Web UI with `--manage-sidecar`, you must export each file in the current shell:
  ```bash
  for f in .env-sirchmunk .env-pageindex .env-ocr .env-mode-router.local; do set -a; . "./$f"; set +a; done
  ```
- **401/500 noise in sidecar startup logs is expected.** The sidecar-manager liveness probes hit sidecar endpoints without a token, so the logs show 401/500 lines. These are probe artifacts, not failures; verify with a token-bearing `/api/v1/status` call instead.
- **`--force` is required to start the API.** `api.enabled` defaults to `false` in `config/settings.yaml`, so `python scripts/start_api.py --serve-ui --force` is the normal launch; without `--force` the startup gate refuses.
- **Read-guard hook rejects edits without a prior spec Read.** Editing `src/`, `scripts/`, `tests/`, or `.agents/plans/` in a Droid session requires having Read the mapped frozen spec first (see `docs/frozen/12_EVALS_READ_DISCIPLINE_SPEC_frozen.md` §3.2). `Grep`, `cat`, or shell reads don't count — the hook tracks the Read tool.
- **`frontend/out` must exist for e2e_web tests.** The Web UI smoke tests skip when the static export hasn't been built; run `(cd frontend && npm ci && npm run build)` first.

## Ingestion gotchas

- **`--force` is incompatible with `--sync` / `--prune` on ingest.** `scripts/ingest.py` rejects the combination (`parser.error`); `--sync`/`--prune` decide per file against ingestion history (and are mutually exclusive with each other and with `--retry-failed`), while `--force` bypasses the incremental skip.
- **Sidecar orphans after `kill -9`.** Closing the hosting terminal or `kill -9` on `start_api.py` skips the ordered teardown, leaving sidecar processes alive. Clean up with:
  ```bash
  lsof -ti :8600 -ti :8584 -ti :8585 -ti :8586 | xargs kill
  ```

## Dependency hygiene

- **The main venv must not gain heavy deps.** torch, RAGAS, and model runtimes stay in optional extras (`rerank`, `eval`) or the sidecar venvs. Adding them to core breaks the install-light, CI-offline posture and would erode the process-isolation red lines.
- **Installing `ragas` upgrades `langchain-core`.** The `[eval]` extra pulls a newer `langchain-core` than other deps pin; after installing, re-run the drift-guard checks and the full `pytest tests -q` to confirm nothing broke before committing.
- **CI stays offline.** The CI-equivalent command runs pytest with `--disable-socket` and a loopback-only allowlist. Any test that silently needs network will fail there even if it passes locally — keep fakes and env gates (`RAG_LLM_INTEGRATION`, etc.) intact.

## Key source files

| File | Role |
|---|---|
| `scripts/start_api.py` | env reading, `--force` gate, sidecar management |
| `scripts/sidecar_manager.py` | probe behavior (source of the 401 noise), ordered teardown |
| `scripts/ingest.py` | `--force` / `--sync` / `--prune` combination rules |
| `.factory/hooks/read_guard.py` | read-before-write enforcement |

## Related pages

- Design rationale behind the dependency rules: `design-decisions.md`
- Token setup and security model: `../security.md`
- Startup walkthrough: `../overview/getting-started.md`
