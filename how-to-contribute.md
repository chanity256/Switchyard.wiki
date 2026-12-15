# How to contribute

Switchyard is developed spec-first with AI-assisted execution. Work is picked up from specs, not ad-hoc: a feature starts as a proposal in `docs/backlog/`, graduates to a numbered spec in `docs/specs/` with a task table and acceptance checklist, gets implemented against frozen contracts, and ends as an authoritative document in `docs/frozen/`.

## Picking up work

1. **Find or write the spec.** Completed work's contracts live in `docs/frozen/` (30+ specs). New features start as `docs/backlog/<name>_backlog.md`, then move to `docs/specs/` once approved. Before touching a module, read the spec that owns it — the mapping from module to spec is listed in `AGENTS.md`.
2. **Read before you edit.** A project hook (`.factory/hooks/read_guard.py`) rejects edits to `src/`, `scripts/`, or `tests/` in an agent session unless the owning frozen spec (or `01_DEV_SPEC_frozen.md`) was read with the Read tool first. Grep does not count.
3. **Branch from the fork's main.** Per the D1 process: new work branches as `feat/<series>-<task>` from the fork (`chanity256/Switchyard`) `main`, pushed over SSH. `main` is branch-protected; PRs must pass the `python` and `frontend` CI jobs.

## The PR loop

- Every PR runs the CI gates: offline pytest with socket isolation (`NO_PROXY='*' pytest tests -q --disable-socket --allow-unix-socket --allow-hosts=127.0.0.1,localhost,::1`), `python scripts/check_redlines.py`, frontend typecheck/lint/test, plus automated Droid review (`.github/workflows/droid-review.yml`).
- The default suite must stay green and offline: no network, no real models, fakes injected everywhere.
- Docs changes are hook-checked too: broken links or unregistered MOC entries fail.

## Definition of done

- Task table and acceptance checklist in the spec updated; spec frozen with the date.
- Offline tests cover the new behavior (and a drift-guard test if a cross-file invariant is involved).
- If docs/ changed, `docs/MOC.md` and the README navigation table updated.
- Gated smoke (real sidecar/model) run only if the spec requires it, behind the env gates.

## Where to go next

- [Development workflow](how-to-contribute--development-workflow) — branch, code, PR, merge cycle
- [Testing](how-to-contribute--testing) — the offline test discipline and gates
- [Debugging](how-to-contribute--debugging) — logs, traces, common failures
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) — code structure rules every module follows
- [Tooling](how-to-contribute--tooling) — CI, skills, hooks, benchmarks
