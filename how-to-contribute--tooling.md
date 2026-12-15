# Tooling and automation

Active contributors: chanity256

## Purpose

The automation that guards Switchyard: CI workflows, project hooks for AI agents, skill mirroring, and the opt-in benchmark scripts. Much of this is defined by the SD series spec, `docs/specs/AI_NATIVE_SDLC_SPEC.md`.

## CI workflows

All live under `.github/workflows/`:

| Workflow | Trigger | What it does |
|---|---|---|
| `ci.yml` | Every PR; pushes to main | Required checks: `python` and `frontend` jobs |
| `agent-evals.yml` | PRs touching steering files; manual dispatch | Real-model agent evals, 5 cases × 3 repeats |
| `droid-review.yml` | Non-draft PRs opened/reopened | Automated Droid PR review |
| `droid.yml` | `@droid` mentions in issues, PRs, and comments | On-demand Droid responses |

### ci.yml — the deterministic gate

Two jobs, both required by branch protection:

- **python**: installs `pip install -e ".[dev,ingest-formats]"` on Python 3.13, then runs the offline test suite with pytest-socket (`NO_PROXY='*' pytest tests -q --disable-socket --allow-unix-socket --allow-hosts=127.0.0.1,localhost,::1`) and `python scripts/check_redlines.py`. The command must stay verbatim-identical to the one documented in AGENTS.md — a drift-guard test locks this.
- **frontend**: Node from `frontend/.nvmrc`, `npm ci`, then `npm run typecheck && npm run lint && npm test`.

No CD and no gated integration tests here — those stay opt-in and local.

### agent-evals.yml — paid, deliberately gated

Runs only when steering files change (`.factory/skills/**`, hooks, `AGENTS.md`, skill mirrors) or on manual dispatch, so ordinary PRs never cost model tokens. Uses a BYOK model via OpenCode (secret `OPENCODE_API_KEY`, read through an apiKeyHelper file so the key never enters the agent's environment). A case passes with at least 2 of 3 runs green. Cases live in `evals/cases/`.

### droid-review.yml — advisory AI review

Shallow checkout, reviews each non-draft PR with the instructions from `.factory/skills/review-guidelines/SKILL.md`, including an automatic security review. Its comments are advisory only — not a required merge check. Review model wiring is the same BYOK OpenCode setup as agent-evals.

## Project hooks for AI agents

- `.factory/hooks/read_guard.py` — pre-edit guard: editing `src/`, `scripts/`, `tests/`, or `.agents/plans/` requires having Read the governing frozen spec first; otherwise the edit is rejected with the required paths listed.
- `.factory/hooks.json` — wires the hooks, including the end-of-turn docs guard that checks docs/ changes for broken links and MOC registration drift.
- `.factory/hooks/test_guard.py` — supporting hook in the same directory.

## Skills single source

Shared skills (auto-builder, docs-governance, qa-tester, resume-writer, skill-creator, project-learner, project-review, review-guidelines) exist only in `.factory/skills/`. Running `python scripts/sync_skills.py` regenerates the `.claude/skills/` and `.github/skills/` mirrors; hand-edits are caught by `tests/unit/test_skill_mirrors.py`. Per-task plans go to `.agents/plans/`.

## Benchmark scripts as opt-in tooling

The `scripts/benchmark_*` families (SB, SBF, LB, RCB suites) compare Sirchmunk agentic search and PageIndex tree retrieval against Hybrid Search on real corpora. They are measurement tools, not tests — they touch real models and sidecars and never run in CI's offline suite. See [Benchmarks](features--benchmarks).

## Key source files

| File | Role |
|---|---|
| `.github/workflows/ci.yml` | Required CI gate (python + frontend) |
| `.github/workflows/agent-evals.yml` | Paid agent steering evals |
| `.github/workflows/droid-review.yml` | Automated PR review |
| `.factory/hooks/read_guard.py` | Read-spec-before-edit guard |
| `scripts/sync_skills.py` | Skill mirror regeneration |

## Related pages

- [Development workflow](how-to-contribute--development-workflow) — how the PR cycle uses this automation
- [Testing](how-to-contribute--testing) — the offline discipline CI enforces
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) — code norms the reviewers check for
