# Evaluation

Active contributors: chanity256

## Purpose

Evaluates retrieval (and, optionally, answer) quality of the RAG pipeline against golden test sets. The stack has two levels: a pluggable evaluator abstraction in `src/libs/evaluator/` (offline engineering metrics, zero LLM) and an orchestration layer in `src/observability/evaluation/` that wires runners, RAGAS, and assembly for both the CLI and the Web UI. It also carries the golden-set maintenance discipline from the GS series, including index-version binding.

## Directory layout

- `src/libs/evaluator/` — evaluator abstraction: base class, custom metrics backend, factory.
- `src/observability/evaluation/` — orchestration: eval runner, composite evaluator, RAGAS adapter, and the shared assembly point.
- `scripts/evaluate.py` — CLI entry point.
- `src/observability/dashboard/services/evaluation_service.py` — service layer shared with the Web UI backend.
- `src/api/routes/evaluations.py` — `POST /evaluations` background-task endpoint.
- `tests/fixtures/` — golden test sets (JSON) and fixture corpora.

## Key abstractions

| Abstraction | Role |
|---|---|
| `BaseEvaluator` | Abstract interface: `evaluate(query, retrieved_ids, golden_ids) -> dict[str, float]`. |
| `CustomEvaluator` | Deterministic offline metrics: `hit_rate`, `mrr`, `hit_at_k`. No LLM, no network. |
| `EvalRunner` | Runs a golden set through HybridSearch, optional answer generation, and an evaluator; aggregates into an `EvalReport`. |
| `RagasEvaluator` | Adapter over the ragas framework (faithfulness / answer_relevancy / context_precision), lazily imported. |
| `CompositeEvaluator` | Combines multiple backends from `evaluation.backends`; isolates per-backend errors. |
| `assembly.py` | Single assembly source for Web UI and CLI (EV series). |

## How it works

1. **Golden test set** (`eval_runner.py`): a JSON file with a `test_cases` list; each case has `query`, `expected_chunk_ids`, optional `expected_sources`, and optional `expected_answer` (the human-verified reference text used by RAGAS; without it RAGAS falls back to reference-free metrics and never treats chunk IDs as answers).
2. **Run** (`EvalRunner.run`): for each case, run hybrid retrieval, then — only if an `AnswerGenerator` was injected — generate an answer and collect contexts. Retrieval and evaluation failures are isolated per case (recorded as errors, batch continues). Results aggregate into per-query detail plus mean metrics.
3. **Evaluator backends**: `custom` is fully offline; `ragas` calls the ragas framework with a judge LLM; `composite` merges backends from `settings.evaluation.backends`. All live in `src/libs/evaluator/` and `src/observability/evaluation/` behind `BaseEvaluator`.
4. **Assembly** (`src/observability/evaluation/assembly.py`, EV series): both `scripts/evaluate.py` and the Web UI `EvaluationService` delegate here. Key functions:
   - `preflight_ragas` — fail-fast check that ragas is installed and that `llm`/`embedding` API keys are not unresolved `${VAR}` placeholders. This runs *before* any answer generation, so a missing `[eval]` dependency never burns LLM tokens.
   - `build_ragas_judge` — reuses the project's own LLM/embedding factories (bridged via `src/observability/evaluation/ragas_adapters.py`), no second HTTP configuration.
   - `evaluator_for_backend` — resolves `custom` / `ragas` / `composite`.
   - `build_default_runner` — injects an `AnswerGenerator` only when the evaluator actually needs generated answers (ragas or a composite containing it). With `evaluation.ragas.enabled` off (the default), composite skips its ragas member entirely: zero tokens, no accidental connection to ragas's built-in OpenAI judge.

## Golden sets and index-version binding

Two sets live in `tests/fixtures/`: the original `tests/fixtures/golden_test_set.json` and the corrected `tests/fixtures/golden_test_set_eval_collection_20261209.json` (GS series). After a loader switch (pypdf → MarkItDown) changed chunk boundaries, the old set's `expected_chunk_ids` hit 0/5 — the corrected set binds `metadata.bound_index` to the exact index version (chroma path, mtime, collections) and documents `query_rewrites` plus an `expected_answers_note`. Re-ingesting, changing chunking config, or switching the embedding model invalidates chunk IDs; per the GS spec you re-label into a *new* file with its own `bound_index`, never edit the old one. The corrected set targets only the `eval` collection (`--collection eval`); it passed end-to-end with hit_rate 1.0 and mrr 0.9.

## Integration points

- **CLI** (`scripts/evaluate.py`): `--test-set`, `--top-k`, `--collection`, `--evaluator` (`custom`/`ragas`/`composite`), and `--retrieval-mode` (`hybrid` / `agentic` / `hybrid+agentic`) with source-level metrics and latency/token comparison for agentic modes. Real sidecars are never invoked automatically: agentic modes require `RAG_AGENTIC_INTEGRATION=1`, otherwise the CLI exits with a usage error (exit code 2). See `applications/cli.md`.
- **Web UI**: `POST /evaluations` (`src/api/routes/evaluations.py`) validates the explicit test-set path (422), enforces a single active evaluation task (409), and submits `EvaluationService.run` as a background task via `src/api/tasks.py`; the frontend Evaluation page (`frontend/app/`) polls task status and renders the persisted report for history comparison. Assembly goes through `assembly.py`, so CLI and UI behave identically.
- **Trace**: each query evaluation runs under a `TraceContext`, so runs appear in query traces.

## Entry points for modification

- New metric backend: subclass `BaseEvaluator` in `src/libs/evaluator/`, register in `src/libs/evaluator/evaluator_factory.py`.
- New orchestration behavior: prefer extending `src/observability/evaluation/assembly.py` — it is the single source both entry points share.
- Golden set maintenance: follow `docs/frozen/29_GOLDEN_SET_REFRESH_SPEC_frozen.md`; read `docs/frozen/30_EVALUATION_RAGAS_SPEC_frozen.md` before touching RAGAS wiring.

## Key source files

| File | Role |
|---|---|
| `src/libs/evaluator/base_evaluator.py` | Evaluator abstract base. |
| `src/libs/evaluator/custom_evaluator.py` | hit_rate / mrr / hit_at_k. |
| `src/libs/evaluator/evaluator_factory.py` | Backend factory. |
| `src/observability/evaluation/eval_runner.py` | `EvalRunner`, golden-set loading, `EvalReport`. |
| `src/observability/evaluation/ragas_evaluator.py` | RAGAS adapter with graceful degradation and NaN filtering. |
| `src/observability/evaluation/ragas_adapters.py` | Bridges project LLM/embedding into ragas judge objects. |
| `src/observability/evaluation/composite_evaluator.py` | Multi-backend composition. |
| `src/observability/evaluation/assembly.py` | Shared assembly + ragas preflight. |
| `scripts/evaluate.py` | CLI with retrieval-mode comparison. |
| `src/observability/dashboard/services/evaluation_service.py` | Web UI service layer. |

Related: [agentic search](features--agentic-search) is compared by `--retrieval-mode`; the evaluation-before-tuning philosophy lives in [design decisions](background--design-decisions); benchmark suites are covered in [benchmarks](features--benchmarks).
