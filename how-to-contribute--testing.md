# Testing

Active contributors: chanity256

## Purpose

How Switchyard's test suites are organized, the offline discipline they follow, and every check you should run before a pull request. The suite currently stands at 197 test files and about 3,800 offline tests, all green on a clean worktree.

## Layout

| Directory | Contents | Files |
|---|---|---|
| `tests/unit/` | Fast, isolated component tests | 167 |
| `tests/integration/` | Multi-component flows, still offline | 16 |
| `tests/e2e/` | CLI and MCP server end-to-end tests | 13 |
| `tests/e2e_web/` | Web UI smoke against a fake backend | 1 |
| `tests/fixtures/` | Golden sets and corpus fixtures | — |

Markers (`unit`, `integration`, `e2e`) are declared in `pyproject.toml` under `pytest.ini_options`, along with `pythonpath=["src"]`.

## The offline rule

Unit and integration tests have zero network access and zero real models. External dependencies are injected as fakes: LLM and embedding backends implement the `Base*` abstracts with canned responses (see `FakeLLM` in `tests/unit/test_chat_engine.py`), and HTTP clients use `httpx.MockTransport`. Real-model or real-sidecar smoke tests only run when explicitly gated (below).

## The CI-equivalent command

CI runs the full suite with networking disabled:

```bash
NO_PROXY='*' pytest tests -q --disable-socket --allow-unix-socket --allow-hosts=127.0.0.1,localhost,::1
```

pytest-socket blocks all sockets except loopback — the e2e_web fake backend starts a local server, so loopback must be allowed. `NO_PROXY='*'` prevents an accidental detour through a system-level local proxy that would still reach the internet. Run exactly this locally; the workflow file `.github/workflows/ci.yml` must stay verbatim-identical to it.

## Log isolation

Tests set `RAG_LOG_ROOT` to a temp directory so trace and log writes never touch the real `logs/` tree; subprocesses inherit the variable. Any test that exercises logging or trace persistence relies on this — see `docs/frozen/07_LOGGING_SPEC_frozen.md`.

## Gated integration tests

Real external services are behind environment gates, skipped by default:

- `RAG_LLM_INTEGRATION=1` — real LLM calls
- `RAG_E2E_INTEGRATION=1` — full-pipeline e2e
- `RAG_AGENTIC_INTEGRATION=1 pytest tests/e2e/test_agentic_mcp.py` — needs a running sirchmunk sidecar

## Drift-guard tests

Some behavior is locked by dedicated guard tests rather than feature assertions:

- Dual registration: extensions supported by the pipeline must be registered in both `src/ingestion/pipeline.py` and `scripts/ingest.py`; a drift-guard test fails if the lists diverge.
- Skill mirrors: shared skills live only in `.factory/skills/`; `tests/unit/test_skill_mirrors.py` fails if the `.claude/skills/` and `.github/skills/` mirrors drift from the source. Regenerate with `python scripts/sync_skills.py`.
- CI command identity: the workflow's pytest invocation must match AGENTS.md.

## Frontend testing

```bash
(cd frontend && npm run typecheck && npm run lint && npm test)   # vitest
(cd frontend && npx playwright install chromium && npm run e2e)  # opt-in
```

Playwright e2e runs against an offline fake backend and requires `frontend/out/` to exist first (`npm ci && npm run build`).

## Agent evals

`evals/run.py` runs behavior evaluations against a real model (`python evals/run.py --case <id> --repeat 1`). These cost tokens and are deliberately excluded from `pytest tests`; CI runs the full set (5 cases × 3 repeats) in `agent-evals.yml` on steering-file changes. Cases live in `evals/cases/` as YAML with required-read and diff-pattern criteria.

## Key source files

| File | Role |
|---|---|
| `pyproject.toml` | pytest config, markers, dependency extras |
| `tests/conftest.py` | `RAG_LOG_ROOT` isolation, shared fixtures |
| `scripts/check_redlines.py` | Static red-line checks run alongside tests |
| `evals/run.py` | Agent evals runner |

## Related pages

- [Development workflow](how-to-contribute--development-workflow) — where testing fits in the PR cycle
- [Tooling and automation](how-to-contribute--tooling) — CI jobs that enforce these commands
- [Benchmarks](features--benchmarks) — opt-in performance suites, distinct from the test suite
