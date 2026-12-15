# By the numbers

Data collected on 2026-12-15. All figures were measured directly from the repository (git history, `find`/`wc`, and a `pytest --collect-only` run). Build outputs, caches, and generated directories (`node_modules`, `.next`, `out`, `playwright-report`, `test-results`, `__pycache__`, `*.egg-info`, `droid-wiki`) are excluded throughout.

## Size

Python dominates the codebase. `src/` holds 26,325 lines across 174 files; `scripts/` adds 19,003 lines across 43 files (CLI, sidecar launchers, benchmark suites); `tests/` holds 55,508 lines across 210 files. The frontend contributes 12,054 lines of TypeScript/TSX across 109 files, plus 128 lines of CSS in 2 files. YAML/JSON configuration (`config/`, `.github/`, `evals/`) adds 827 lines.

Total Python: 100,836 lines. Total across measured languages: ~113,400 lines.

```mermaid
xychart-beta
    title "Lines of code by area"
    x-axis ["src (py)", "scripts (py)", "tests (py)", "frontend (ts/tsx)"]
    y-axis "Lines" 0 --> 60000
    bar [26325, 19003, 55508, 12054]
```

| Category | Files | Notes |
|---|---|---|
| Python source (`src/`) | 174 | application code |
| Python scripts (`scripts/`) | 43 | CLI, sidecars, benchmarks |
| Python tests (`tests/`) | 210 | unit / integration / e2e |
| Frontend TS/TSX | 109 | Next.js app, components, lib |
| CSS | 2 | frontend styles |
| YAML/JSON config | — | 827 lines (config, CI, evals) |

Scripts (`*.sh`): 10. Documentation: 64 Markdown files under `docs/`.

## Test-to-code ratio

Test Python (55,508 lines) is ~1.22x the production Python (45,328 lines across `src/` + `scripts/`). A `pytest --collect-only` run collects 3,905 test cases, all offline and deterministic per the project's red lines. The 210 test files outnumber the 174 source files in `src/` — there is more than one test file per source file on average.

## Complexity

Average file size by top-level `src/` directory (lines per Python file):

| Directory | Files | Total lines | Avg lines/file |
|---|---|---|---|
| `src/core/` | 30 | 6,102 | 203 |
| `src/ingestion/` | 19 | 4,126 | 217 |
| `src/mcp_server/` | 8 | 1,363 | 170 |
| `src/observability/` | 19 | 3,053 | 160 |
| `src/libs/` | 67 | 8,408 | 125 |
| `src/api/` | 31 | 3,273 | 105 |

`src/libs/` has the most files but the smallest average (one abstract + factory per pluggable backend, as designed). `src/core/` and `src/ingestion/` carry the largest average files.

Largest source files (lines):

| File | Lines |
|---|---|
| `tests/unit/test_benchmark_rcb.py` | 1,834 |
| `scripts/benchmark_sirchmunk_vs_hybrid.py` | 1,683 |
| `src/core/settings.py` | 1,573 |
| `scripts/benchmark_rcb.py` | 1,537 |
| `scripts/pageindex/poc_compare.py` | 1,496 |
| `scripts/ingest.py` | 1,342 |
| `tests/fixtures/generate_qa_test_pdfs.py` | 1,039 |
| `tests/unit/test_benchmark_sirchmunk_vs_hybrid.py` | 913 |
| `src/ingestion/pipeline.py` | 878 |
| `scripts/benchmark_longdoc_vs_hybrid.py` | 875 |

The list is a mix of the config model (`src/core/settings.py`), the ingestion core (`src/ingestion/pipeline.py`), and large benchmark scripts — not unexpected, since benchmark suites embed corpus setup and question sets inline.

## Activity

Commit history on the main line (617 total commits):

```mermaid
xychart-beta
    title "Commits per month"
    x-axis ["2026-03", "2026-08", "2026-09", "2026-10", "2026-11", "2026-12"]
    y-axis "Commits" 0 --> 280
    bar [3, 75, 4, 132, 264, 139]
```

2026-12 covers only the first 15 days and is on pace to exceed November. The sparse early months reflect branch restructuring (the default branch is a squashed single commit; full history lives on `dev`).

Most-changed source files in the last 90 days (touches; non-test files highlighted by the survey as known hotspots are confirmed):

| File | Touches |
|---|---|
| `src/core/settings.py` | 20 |
| `tests/unit/test_eval_judges.py` | 10 |
| `tests/unit/test_config_loading.py` | 9 |
| `scripts/start_api.py` | 9 |
| `scripts/benchmark_sirchmunk_vs_hybrid.py` | 8 |
| `scripts/benchmark_longdoc_vs_hybrid.py` | 8 |
| `src/observability/dashboard/pages/query_playground.py` | 7 |
| `src/ingestion/pipeline.py` | 7 |
| `src/core/chat/engine.py` | 7 |
| `evals/run.py` | 7 |

The hotspot table confirms the survey's four known hotspots and extends it: the config model (`src/core/settings.py`) is touched roughly twice a week, and benchmark scripts appear frequently as new evaluation suites land.

## Bot-attributed commits

Of 617 commits, 480 (~77.8%) contain at least one `Co-authored-by` trailer, and 481 trailer lines mention a bot. Bots appearing:

- `factory-droid[bot]` — 475 mentions (GitHub noreply address 138933559)
- `amp@ampcode.com` — 3 mentions (Sourcegraph Amp)

This is a **lower bound** on AI-assisted work: it counts only commits that carry a formal `Co-authored-by` trailer. AI-assisted edits squashed by the human author without the trailer, or sessions where the agent's commits were amended, are invisible to this count. Combined with the 30+ frozen specs and agent-evals CI in `.github/`, the trailer count nonetheless shows the project is predominantly developed through AI-agent collaboration under human review.
