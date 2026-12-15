# Glossary

Project vocabulary as used in code, specs, and docs. Series codes come from the frozen-spec naming convention (`docs/frozen/`).

## Core concepts

- **Collection** — a named partition of ingested documents. All stores scope records by collection; ingest and query both take `--collection` (default `default`). Agentic search narrows its starting file set to a collection's ingestion history.
- **Chunk** — a split unit of a document (`src/ingestion/chunking/document_chunker.py`), the record type flowing through every store.
- **Hybrid search** — the main retrieval path: dense vector recall + BM25 sparse recall, merged by RRF, optionally reranked (`src/core/query_engine/hybrid_search.py`).
- **RRF (reciprocal rank fusion)** — rank-based fusion with smoothing constant `rrf_k` in `src/core/query_engine/fusion.py`.
- **Rerank / top_m** — second-stage reordering of fused candidates (cross-encoder or LLM); `top_m` caps how many candidates enter rerank.
- **Golden test set** — an evaluation question set with expected sources/answers, stored under `tests/fixtures/`, optionally bound to an index version (`metadata.bound_index`, GS series).
- **Trace** — a JSON Lines record of one ingestion or query run's stages, written daily to `logs/traces/` and rendered by the Web UI trace pages.
- **Sidecar** — a helper process in its own virtualenv (sirchmunk, PageIndex, OCR) called over HTTP only; the main venv never imports its libraries.
- **Red line (红线)** — an inviolable engineering rule, statically checked by `scripts/check_redlines.py` (e.g., no sirchmunk import in the main venv, MCP stdout purity).

## Retrieval modes (Chat)

- **Hybrid** — the default dense+BM25+rerank path.
- **Agentic (FAST/DEEP)** — sirchmunk sidecar search; DEEP runs LLM iteration loops and can take tens of seconds (`allow_deep` gates it).
- **Auto** — a decision model routes each query to a retrieval mode, with a configured fallback on failure (MR series, `src/libs/mode_router/`).
- **Longdoc (tree search)** — PageIndex sidecar tree retrieval returning section/line/page-level citations (PI series, `src/libs/tree_search/`).
- **Agentic third route** — agentic search invoked inside HybridSearch as a conditional third recall path (`agentic_search.trigger: tool_only|fallback|always`).

## Process and workflow terms

- **Frozen spec** — a closed, authoritative design document in `docs/frozen/` (e.g., `01_DEV_SPEC_frozen.md`). Task tables in frozen specs are not extended; new work goes through backlog first.
- **Backlog** — candidate feature proposals in `docs/backlog/` (files end `_backlog`); promoted to `docs/specs/` when started, then frozen when done.
- **MOC** — Map of Content; `docs/MOC.md` indexes all docs and hook tests verify links and registration.
- **Series code** — the prefix tagging a feature series and its spec (IR ingestion robustness, WC WebUI chat, LG logging, KE knowledge evolution, MR mode router, AC agentic collection isolation, PI PageIndex, CER cross-encoder, OCR, MS multi-sidecar, RMU reranker multilingual, SB/SBF/LB/RCB benchmarks, TP trace perf, GS golden set, EV evaluation/RAGAS, SPE sirchmunk PDF evidence, SD AI-native SDLC, WR workspace rename).
- **Read guard** — a project hook (`.factory/hooks/read_guard.py`) that rejects edits to `src/`, `scripts/`, `tests/` unless the relevant frozen spec was read with the Read tool in the session.
- **Drift guard** — a unit test that locks a cross-file invariant, e.g., extension registration parity between `src/ingestion/pipeline.py` and `scripts/ingest.py`, or skill mirror freshness.
- **Skill single source** — shared agent skills live only in `.factory/skills/`; `python scripts/sync_skills.py` mirrors them to `.claude/skills/` and `.github/skills/`.
- **`RAG_PROJECT_ROOT`** — env var overriding the anchored project root used to resolve relative data paths and agentic allowlists (`src/core/project_root.py`, RA series).
- **`RAG_API_TOKEN`** — bearer token required for non-loopback Web UI access (`src/api/security.py`), separate from sidecar tokens like `SIRCHMUNK_API_TOKEN`.
- **PathGuard** — two-layer agentic search path protection (`src/mcp_server/tools/agentic_search.py`): validate requested paths against `allowed_roots`/`denied_substrings` before calling, and discard out-of-allowlist evidence after.
- **Incremental ingest** — SHA256-keyed skip logic in `src/ingestion/pipeline.py`; re-ingesting an unchanged file is a no-op.
