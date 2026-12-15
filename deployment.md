# Deployment

Active contributors: chanity256

## Purpose

Switchyard is a local-first project: it runs on your machine, binds to loopback, and has no production deployment story — no Docker images, no cloud targets, no release pipeline. "Deploying" it means building the frontend and starting the API server on 127.0.0.1:8600. This page describes how that actually works.

## The one-command launcher

```bash
cd <repo root> && source .venv/bin/activate
for f in .env-sirchmunk .env-pageindex .env-ocr .env-mode-router.local; do set -a; . "./$f"; set +a; done
python scripts/start_api.py --serve-ui --force --manage-sidecar
```

`scripts/start_api.py` is the real lifecycle owner:

- Serves the API plus the static frontend on `api.host:api.port` (default 127.0.0.1:8600). `--serve-ui` forces `api.serve_ui=true`; `--force` overrides `api.enabled=false`.
- With `--manage-sidecar`, walks the sidecar registry in `scripts/sidecar_manager.py` (sirchmunk `:8584`, pageindex `:8585`, ocr `:8586`), probes each health endpoint, and starts only the sidecars whose `<config>.enabled` is true. Already-running sidecars are reused, never taken over.
- `--sidecars sirchmunk,pageindex` limits management to a subset; it is ignored without `--manage-sidecar`.
- On exit — including Ctrl-C or a mid-startup interrupt — managed sidecars are torn down in reverse order. Each sidecar runs in its own process group (`start_new_session=True`), so teardown uses `killpg`, with SIGTERM then a 10-second wait then SIGKILL.

## Env-file loading discipline

`start_api.py` reads only its own environment; it never loads `.env-*` files itself. Tokens for sidecars and the mode router must be exported into the shell before launch, which is what the `set -a; . ./.env-sirchmunk; set +a` loop does. Forgetting this shows up as sidecar 401s (the startup-log 401/500 lines from tokenless probes are expected noise, not failures).

## Security posture

Everything binds to loopback only. `src/api/security.py` enforces the pairing rule at startup: a non-loopback `api.host` without a configured `RAG_API_TOKEN` fails fast with `ConfigError` — the token is required precisely because binding beyond loopback changes the trust model. Sidecars authenticate with their own Bearer tokens (`SIRCHMUNK_API_TOKEN` etc.). This is a deliberate local-first design, not a partial production hardening.

## Why `api.enabled` defaults to false

The API server is the Web UI backend, not the library's only entry point — the CLI scripts and the MCP server work without it. Defaulting to off prevents an accidental long-running network listener when someone only wanted `scripts/query.py`; `--force` is the explicit opt-in.

## Frontend build requirement

`--serve-ui` hosts `frontend/out/`, which does not exist until you build it:

```bash
(cd frontend && npm ci && npm run build)
```

The frontend is a Next.js static export. Without the build, the UI serves nothing (the `tests/e2e_web` smoke suite skips as well).

## Manual alternative

You can run each piece in its own terminal: each sidecar via its `scripts/<name>/start_sidecar.sh`, then `python scripts/start_api.py --serve-ui --force` without `--manage-sidecar`. In that mode `start_api.py` neither starts nor reaps sidecars — you own their lifecycle, and orphans are cleaned up with `lsof -ti :8600 -ti :8584 -ti :8585 -ti :8586 | xargs kill`.

## CI as the deployment gate

There is no deploy step, so CI is the gate that keeps `main` deployable at any moment. `.github/workflows/ci.yml` runs the offline test suite with socket isolation (`NO_PROXY='*' pytest tests -q --disable-socket --allow-unix-socket --allow-hosts=127.0.0.1,localhost,::1`) and `python scripts/check_redlines.py`; a separate workflow runs the frontend typecheck/lint/vitest, and agent evals run on their own schedule because they spend real tokens.

## Fork and PR process

Per the project's D1 discipline: the upstream `origin` is read-only; work happens on a fork (`chanity256`), whose `main` is branch-protected — everything goes through a PR with the `python` and `frontend` checks required (admins included). New work branches from `fork/main` as `feat/<series>-<task>`; pushes use SSH (`git@github.com:chanity256/Switchyard.git`) because the `gh` token lacks the `workflow` scope; merges are merge commits. Details live in [development workflow](how-to-contribute--development-workflow).

## Key source files

| File | Role |
| --- | --- |
| `scripts/start_api.py` | Launcher: settings overrides, sidecar orchestration, uvicorn entry |
| `scripts/sidecar_manager.py` | Sidecar registry, probe/start/stop lifecycle |
| `src/api/security.py` | Binding/token fail-fast rule |
| `config/settings.yaml` | `api.*` and sidecar `enabled` flags |
| `.github/workflows/ci.yml` | CI gate |

## Related pages

- [Sidecars](applications--sidecars) — what each sidecar does and its own config.
- [Web UI](applications--web-ui) — what `frontend/out` contains.
- [REST endpoints](api--rest-endpoints) — what the launched server exposes.
- [Getting started](overview--getting-started) — install and first-run steps.
