# CLI

Active contributors: chanity256

The operator-facing entry points live in `scripts/` as standalone Python scripts run with the main venv (`python scripts/<name>.py`). They share the same `config/settings.yaml` and storage layer as the Web UI and MCP server. Two of them — `scripts/ingest.py` and `scripts/query.py` — are the fastest way to exercise the pipeline and retrieval stack without starting a server.

## Script table

| Script | Purpose |
|---|---|
| `scripts/ingest.py` | Ingest files or directories into BM25 + vector + image stores |
| `scripts/query.py` | Run hybrid retrieval from the terminal |
| `scripts/evaluate.py` | Evaluate retrieval against a golden test set |
| `scripts/start_api.py` | Start the FastAPI/Web UI server and optionally manage sidecars |
| `scripts/pageindex_sync.py` | Sync tree-search indexes from ingested markdown (`--collection`, `--dry-run`) |
| `scripts/migrate_traces.py` | Migrate legacy trace files (`--src`/`--dest`, `--dry-run`) |
| `scripts/check_redlines.py` | Static check of architectural red lines (sirchmunk import, llm_fallback, MCP stdout) |
| `scripts/measure_process.py` | Offline process metrics from git history (`--json`, `--rev`) |
| `scripts/sync_skills.py` | Mirror `.factory/skills/` into `.claude/` and `.github/` (`--check` validates) |

Benchmark scripts (`scripts/benchmark_*.py`) are research harnesses for the SB/SBF/LB/RCB evaluation suites; see `docs/frozen/` for their specs.

## The four main scripts

### `scripts/ingest.py`

Ingests a file or directory (`--path`, `--collection`, default `default`). Beyond plain ingestion it offers maintenance modes — `--sync` (ingest new/changed files and clean up documents that vanished from disk), `--prune` (cleanup only), `--retry-failed` (re-run failed records from the ingestion history for the collection), `--dry-run` (print the plan without writing, only with `--sync`/`--prune`), and `--force` (skip integrity checks and force re-ingest; incompatible with `--sync`/`--prune`). `--verbose` prints per-stage pipeline progress. Exit codes are meaningful: 0 (`EXIT_OK`) success, 1 (`EXIT_FAILURE`) runtime failure, 2 (`EXIT_USAGE`) bad arguments or component assembly failure.

Note the dual-registration rule: extensions supported here must also be registered in `src/ingestion/pipeline.py`, locked by a drift-guard test. The pipeline itself is described in [Features](features).

### `scripts/query.py`

Runs one hybrid query (`--query` required) and prints the fused result. `--verbose` shows intermediate stages (dense, sparse, fusion, rerank), `--no-rerank` skips the reranker, `--agentic` adds the third agentic route (requires `agentic_search.enabled=true`), and `--top-k`/`--collection` scope the search. The dense + BM25 + RRF + rerank stack it drives is part of the core query engine, covered in [Architecture](overview--architecture).

### `scripts/evaluate.py`

Evaluates retrieval against a golden test set (`--test-set`, default from `settings.evaluation.golden_test_set`; relative paths resolve from the repo root, and golden sets are bound to index versions per `docs/frozen/29_GOLDEN_SET_REFRESH_SPEC_frozen.md`). `--evaluator` selects `custom`, `ragas`, or `composite` (the default, assembled from `settings.evaluation.backends`). `--retrieval-mode` selects `hybrid` (baseline), `agentic` (pure third route), or `hybrid+agentic` (third route injected into the hybrid orchestrator, fired per the trigger setting), with `--agentic-trigger` overriding that trigger per run. See [Evaluation](features--evaluation).

### `scripts/start_api.py`

Starts the FastAPI server on 127.0.0.1:8600. `--serve-ui` makes it host the built `frontend/out/`; `--force` overrides `api.enabled=false` (the config default); `--host`/`--port`/`--config` override settings. `--manage-sidecar` hands sidecar lifecycle to `scripts/sidecar_manager.py` (probe, start, reverse-order teardown), and `--sidecars sirchmunk,pageindex` manages a subset — see [Sidecars](applications--sidecars). Startup expects tokens exported in the shell (`.env-sirchmunk`, `.env-pageindex`, `.env-ocr`, `.env-mode-router.local`); the script does not load `.env-*` files itself. See [Getting started](overview--getting-started) for the full command sequence.

## Entry points for modification

- Read `docs/frozen/01_DEV_SPEC_frozen.md` first — the read-guard hook blocks edits to `scripts/` until the spec has been read in-session.
- `scripts/ingest.py` changes that touch supported extensions must update both registration sites (drift-guard test `tests/` enforces this).
- `scripts/check_redlines.py` whitelist changes go through `docs/frozen/13_SIRCHMUNK_KNOWLEDGE_EVOLUTION_SPEC_frozen.md`.
- `scripts/start_api.py` sidecar handling follows `docs/frozen/22_MULTI_SIDECAR_MANAGEMENT_SPEC_frozen.md` and `docs/frozen/09_WEBUI_SIDECAR_SPEC_frozen.md`.
