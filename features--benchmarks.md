# Benchmarks

Active contributors: chanity256

## Purpose

Standalone comparison suites that pit the production hybrid retrieval stack against the agentic sidecar (sirchmunk), the PageIndex tree-retrieval sidecar, and ablations of itself. Unlike the in-process evaluation stack, these are gated scripts driven by frozen specs, producing pre-registered statistical comparisons and written reports. They answer the "which retrieval mode for which workload" question that [evaluation](features--evaluation) alone cannot.

## Directory layout

All suites live as `scripts/benchmark_*.py` scripts; raw run data goes under `cache/benchmarks/` (gitignored); written analyses live in `docs/analysis/`.

## Key abstractions

| Suite | Script(s) | Compares |
|---|---|---|
| SB | `scripts/benchmark_sirchmunk_vs_hybrid.py` | Hybrid (production rerank) vs Sirchmunk FAST/DEEP |
| SBF | `scripts/benchmark_sbf_suite_c.py`, `scripts/benchmark_sbf_hotpotqa.py` | Freshness/TCO follow-ups + external HotpotQA anchor |
| LB | `scripts/benchmark_longdoc_vs_hybrid.py` | PageIndex tree retrieval vs Hybrid |
| RCB | `scripts/benchmark_rcb.py` | The SB conclusion re-validated on a real corpus |
| Helpers | `scripts/benchmark_blind_judge.py`, `scripts/benchmark_judge_blind.py` | Blind LLM judge with agreement audit gates |
| Corpus builders | `scripts/benchmark_build_sb_corpus.py`, `scripts/benchmark_build_sb5_corpus.py`, `scripts/benchmark_build_suites.py` | Deterministic corpus/question construction |
| Ops | `scripts/benchmark_ingest_sb_corpus.py`, `scripts/benchmark_validate_sb_questions.py`, `scripts/benchmark_canary_probe.py`, `scripts/benchmark_sb5_perf.py` | Ingestion, question validation, canary, performance suite D |

## How it works

- **Gated, standalone, not part of pytest.** These scripts touch real sidecars, real models, and real cost; none run under `pytest tests`. They are driven by four frozen specs (`docs/frozen/SIRCHMUNK_HYBRID_BENCHMARK_SPEC_frozen.md`, `docs/frozen/25_SIRCHMUNK_HYBRID_BENCHMARK_FOLLOWUP_SPEC_frozen.md`, `docs/frozen/26_LONGDOC_HYBRID_BENCHMARK_SPEC_frozen.md`, `docs/frozen/27_SIRCHMUNK_HYBRID_REAL_CORPUS_BENCHMARK_SPEC_frozen.md`) and typically require live sidecars plus an explicit gate.
- **Snapshot-isolated storage.** Each suite materializes its own store snapshot (`prepare_store` in `scripts/benchmark_sbf_suite_c.py`, per-suite dirs under `cache/benchmarks/`), so experiments never contaminate `data/db/chroma/`.
- **Pre-registered statistics.** Comparisons are registered before running: paired exact tests with Holm correction and Cohen's h in the SB report; per-question, per-round pairing with a fixed-seed 10,000-sample sign-flip `paired_p` in the LB report. Small n (< 10) reports descriptive stats only. Blind-judge runs include an audit gate requiring human-vs-judge agreement (LB Phase 1: 0.9754 ≥ 0.85 PASS).
- **Four-layer metrics** (LB): retrieval recall, answer strict-accuracy via blind judge, citation faithfulness, and latency/cost.

## Headline findings

- **SB:** on the 31-file multi-format self-built corpus, production Hybrid wins retrieval groundedness decisively (all-support recall@5, 28:1 and 28:4 paired wins, Holm-corrected p < 1e-4); Sirchmunk's real value is latency and scale slope, not retrieval quality — its high judge scores with low L1 recall come from answering confidently without gold evidence.
- **SBF Suite C:** after a 12-hour stale window, Hybrid built on an outdated ingestion history recalls 0.000 — collection-bounded Sirchmunk is *also* stale because its collection scoping derives from the same ingestion history; only explicit `paths` scoping delivers index-free freshness (0.650–0.850), still below a re-built Hybrid (0.950). Freshness must be bought with re-ingestion either way.
- **SBF HotpotQA (Suite B):** external benchmark anchor guarding against conclusions that only hold on self-built corpora.
- **LB:** on traditional RAG-advantage questions Hybrid wins outright (strict accuracy 0.958 vs 0.444, `paired_p = 0.0005`); on 10-K cross-document questions the difference is not significant (`paired_p = 0.378`), and LongDoc tree retrieval's edge is citation faithfulness (0.69–0.95 vs 0.35–0.91), at roughly 10x latency. Verdict: keep Hybrid as default; LongDoc does not enter the mode router's auto candidates.
- **RCB:** the Hybrid conclusion reproduces on a real corpus (repo-level groundedness 16:0 and 37:0, p ≤ 5.2e-4), with a new "coverage collapse" failure mode — Sirchmunk times out en masse under a 30s budget, mostly recovering at 120s.

## Integration points

- Full reports: `docs/analysis/SIRCHMUNK_VS_HYBRID_BENCHMARK_REPORT.md` (SB/SBF, sections on statistics, judge reliability, refusal attribution, Suite D performance, cost) and `docs/analysis/longdoc-vs-hybrid-benchmark.md` (LB, per-suite tables and evolution verdicts).
- The systems being compared: [query engine](systems--query-engine) (hybrid dense+BM25+RRF+rerank) and [agentic search](features--agentic-search) (sirchmunk sidecar). Mode selection outcomes feed the mode router design.

## Entry points for modification

- New comparison or suite variant: new `scripts/benchmark_*.py` script plus a spec under `docs/backlog/` first; the existing frozen specs' task tables are closed and do not accept new tasks.
- Changing a corpus, question set, or judging protocol: edit the corresponding frozen spec first, then the script — headline numbers in `docs/analysis/` cite specific spec versions and commits.
- Judge behavior: `scripts/benchmark_blind_judge.py` / `scripts/benchmark_judge_blind.py`; the agreement audit gate threshold is fixed by the specs.

## Key source files

| File | Role |
|---|---|
| `scripts/benchmark_sirchmunk_vs_hybrid.py` | SB main suite. |
| `scripts/benchmark_sbf_suite_c.py` | Freshness + TCO orchestration (break-even curve, timings). |
| `scripts/benchmark_sbf_hotpotqa.py` | HotpotQA external anchor. |
| `scripts/benchmark_longdoc_vs_hybrid.py` | LB main suite. |
| `scripts/benchmark_rcb.py` | Real-corpus cross-validation. |
| `scripts/benchmark_blind_judge.py`, `scripts/benchmark_judge_blind.py` | Blind judge tooling. |
| `scripts/benchmark_build_sb_corpus.py`, `scripts/benchmark_build_sb5_corpus.py`, `scripts/benchmark_build_suites.py` | Corpus and suite builders. |
| `scripts/benchmark_sb5_perf.py`, `scripts/benchmark_canary_probe.py` | Performance suite and canary checks. |

Related: [evaluation](features--evaluation) for the in-process golden-set stack; [design decisions](background--design-decisions) for how these results shaped defaults.
