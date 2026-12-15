# Development workflow

Active contributors: chanity256

## Purpose

How a change goes from an idea to a merged commit in Switchyard: branches, the read-guard discipline, testing on the way, pull requests, and merge rules.

## Repository setup

Switchyard uses a fork-based flow. The canonical fork is `chanity256/Switchyard`:

- `origin` points to the upstream repo and is read-only; you never push there.
- Push to the fork over SSH: `git@github.com:chanity256/Switchyard.git`. HTTPS pushes fail for workflow changes because the `gh` token lacks the `workflow` scope.
- `fork/main` is branch-protected: every change lands through a pull request, and both CI jobs (`python` and `frontend`) must pass. Admins are restricted too, so the owner merges the same way as anyone else.
- Merges are merge commits, not squashes.

## Branch naming

New work branches off `fork/main` as `feat/<series>-<task>`, where the series code matches the governing spec (for example `feat/wc-*` for Web UI chat work, `feat/ir-*` for ingestion robustness). This keeps PR titles traceable to the spec task table.

## Read before you edit

A Droid session enforces spec reading through the project hook `.factory/hooks/read_guard.py`: before editing anything under `src/`, `scripts/`, `tests/`, or `.agents/plans/`, you must have Read the governing frozen spec (at minimum `docs/frozen/01_DEV_SPEC_frozen.md`; ingestion work also requires `docs/frozen/04_INGESTION_ROBUSTNESS_SPEC_frozen.md`). If you skip this, the edit is rejected with a list of required reading. AGENTS.md's "开发文档参考" section maps each change area to its spec — check that table first.

## Coding loop

1. Pick or propose a task. Finished specs' task tables are closed; new features start as a proposal in `docs/backlog/` and are promoted to a spec in `docs/specs/` after acceptance.
2. Read the relevant frozen spec's module contract and acceptance criteria.
3. Implement, keeping the red lines: no `sirchmunk` imports in the main venv, MCP stdout stays JSON-RPC-only, supported extensions stay dual-registered.
4. Add or extend offline tests for the behavior (see [testing](how-to-contribute--testing)).

## Documentation hooks

Two hooks fire around your edits:

- `read_guard.py` (pre-edit, described above).
- The docs guard from `.factory/hooks.json` checks every docs/ change for structural drift — broken links and unregistered entries in `docs/MOC.md`. Structural problems must be fixed; semantic-sync issues are surfaced as reminders.

If you add or remove any file under `docs/`, update `docs/MOC.md` and the README's development-docs table in the same change.

## Pull requests

A PR should:

- Name the series and task it implements.
- Pass both CI jobs. The CI commands are documented verbatim in AGENTS.md's "常用命令" and kept identical in `.github/workflows/ci.yml` — run them locally before pushing:
  - `NO_PROXY='*' pytest tests -q --disable-socket --allow-unix-socket --allow-hosts=127.0.0.1,localhost,::1`
  - `python scripts/check_redlines.py`
- Expect an automated Droid review (advisory only, not a required check).
- For agent-behavior changes, expect the agent evals workflow to trigger.

After review, the change merges into `fork/main` as a merge commit.

## Process automation

The AI-native SDLC series (`docs/specs/AI_NATIVE_SDLC_SPEC.md`) drives the automation around this loop: CI gates (SD1), AI PR review (SD2), agent evals (SD3), scheduled maintenance loops (SD4), and process metrics via `python scripts/measure_process.py` (SD5). The result is maintained in `docs/analysis/process-metrics.md`.

## Key source files

| File | Role |
|---|---|
| `AGENTS.md` | Contributor contract: commands, red lines, submission flow |
| `docs/specs/AI_NATIVE_SDLC_SPEC.md` | SD series: CI, review, evals, metrics |
| `.factory/hooks/read_guard.py` | Pre-edit spec-reading guard |
| `.factory/hooks.json` | Hook wiring including the docs guard |
| `.github/workflows/ci.yml` | Required CI checks on every PR |

## Related pages

- [Testing](how-to-contribute--testing) — what to run and why tests stay offline
- [Tooling and automation](how-to-contribute--tooling) — CI workflows, hooks, and skills in detail
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) — code structure norms
- [Getting started](overview--getting-started) — install and run basics
