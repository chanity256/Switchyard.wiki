# Query engine

Active contributors: chanity256

## Purpose

The query engine is the retrieval core of Switchyard: it turns a user query into a ranked list of chunks by running two independent recall routes (dense semantic via Chroma, sparse keyword via BM25), fusing their rankings with Reciprocal Rank Fusion, optionally triggering a third agentic route through the sirchmunk sidecar, optionally re-scoring the fused candidates with a cross-encoder, and post-filtering the survivors. Callers — the MCP `query_knowledge_hub` tool, the Web UI Chat/Playground, and the CLI — all converge on `HybridSearch.search()`; only response formatting differs per surface.

## Directory layout

```
src/core/query_engine/
├── hybrid_search.py     # orchestrator: routes, trigger, fusion, post-filter
├── query_processor.py   # keyword extraction + filters parsing
├── dense_retriever.py   # embedding + vector store recall
├── sparse_retriever.py  # BM25 scoring + get_by_ids merge
├── fusion.py            # RRF fusion (pure math + N-route wrapper)
├── reranker.py          # core-side rerank orchestration + fallback
├── agentic_trigger.py   # third-route trigger strategy
└── agentic_dedup.py     # post-fusion dedup + context expansion
src/core/response/
├── response_builder.py  # MCP tool result assembly
├── citation_generator.py# [1]/[2] citations + structured citations
└── multimodal_assembler.py # base64 image content append
```

## Key abstractions

| Abstraction | Contract | Where |
|---|---|---|
| `RetrievalResult` / `ProcessedQuery` | chunk_id, score, text, metadata; query + keywords + filters | `src/core/types.py` |
| `QueryProcessor` | regex tokenizer (latin words + CJK unigrams) aligned with the ingestion-side `SparseEncoder.default_tokenize`; stopword filter with fallback to raw tokens so keywords are never empty | `src/core/query_engine/query_processor.py` |
| `DenseRetriever` | `embed([query])` must return exactly one non-empty vector, then `vector_store.query(vector, top_k, filters)` — filters become a Chroma `where` pre-filter | `src/core/query_engine/dense_retriever.py` |
| `SparseRetriever` | BM25 index gives `{chunk_id, score}`; text/metadata merged back via `vector_store.get_by_ids`; dead index entries are skipped with a warning | `src/core/query_engine/sparse_retriever.py` |
| `RRFFusion` | `Score(id) = Σ 1/(k + rank)`; deterministic tie-break by chunk_id; N-route `fuse_routes` with payload priority dense > sparse > agentic | `src/core/query_engine/fusion.py` |
| `Reranker` | core-side wrapper: `RetrievalResult → RerankCandidate → backend.rerank → RetrievalResult`; never rewrites text/metadata | `src/core/query_engine/reranker.py` |
| `AgenticTrigger` | pure function: `(strategy, top_score, result_count) → TriggerDecision` | `src/core/query_engine/agentic_trigger.py` |
| `ResponseBuilder` / `CitationGenerator` / `MultimodalAssembler` | MCP tool result with Markdown `[n]` markers plus `structuredContent.citations` and appended image content | `src/core/response/` |

All dependencies are injectable (fakes for offline tests); uninjected components are built through the factories described in [Pluggable libs](systems--pluggable-libs).

## How it works

```mermaid
flowchart TD
    Q[query + optional filters] --> QP[QueryProcessor<br/>keywords + filters]
    QP --> DR[DenseRetriever<br/>embed + Chroma query<br/>top_k_dense=20]
    QP --> SR[SparseRetriever<br/>BM25 + get_by_ids<br/>top_k_sparse=20]
    DR -->|failure| DEG[degrade: keep other route]
    SR -->|failure| DEG
    DR --> F{agentic enabled?}
    SR --> F
    F -->|trigger=tool_only or<br/>fallback signals sufficient| FU[RRF fusion<br/>fuse / fuse_routes]
    F -->|fallback: top_score &lt; threshold<br/>or results &lt; min_results| AG[agentic retriever<br/>sirchmunk HTTP]
    AG -->|failure| FU
    AG --> DEDUP[agentic_dedup:<br/>drop overlap ≥ 0.8,<br/>expand snippets via PathGuard]
    DEDUP --> FU
    FU --> PF[post-filter + top_k_final=10]
    PF --> RR{rerank backend?}
    RR -->|cross_encoder| CE[CrossEncoderScorer<br/>bge-reranker-v2-m3<br/>top_m=10, max_length=1024]
    RR -->|none / llm| OUT[fused order]
    CE -->|error or torch missing| OUT
    RR --> OUT[final RetrievalResult list]
    OUT --> RB[ResponseBuilder + citations<br/>+ multimodal images]
```

### Two-path recall

`DenseRetriever` embeds the raw query and queries Chroma (`config/settings.yaml` `retrieval.top_k_dense: 20`), passing `filters` through as a pre-filter. `SparseRetriever` scores the extracted keywords against the persisted BM25 JSON index (`data/db/bm25/index.json`, loaded best-effort; missing file means an empty in-memory index) and fetches full text/metadata from the vector store by chunk id — both indexes share the same chunk_id space because the query tokenizer and the ingestion tokenizer are drift-guard-locked to the same tokenization. Either route failing alone degrades to the other; both failing raises `HybridSearchError`.

### RRF fusion

`rrf_fuse_rankings` in `src/core/query_engine/fusion.py` is a pure function over per-route id rankings: each chunk accumulates `1/(k + rank)` with `retrieval.rrf_k: 60`, ties broken deterministically by chunk_id. When the agentic route triggers, `fuse_routes` fuses three routes and assigns each chunk's text/metadata from the highest-priority route that saw it (dense > sparse > agentic, independent of dict order).

### Rerank stage

`Reranker` (`src/core/query_engine/reranker.py`) converts the fused top candidates to `RerankCandidate`s and calls the configured backend from `rerank.backend`:

- `cross_encoder` — `CrossEncoderReranker` (`src/libs/reranker/cross_encoder_reranker.py`) scores the top `rerank.top_m: 10` candidates. Its scorer, `CrossEncoderScorer` (`src/libs/reranker/cross_encoder_scorer.py`), wraps `sentence_transformers.CrossEncoder` with the default model `BAAI/bge-reranker-v2-m3`. Construction is zero-IO: the model loads lazily on first rerank, in-process once. `rerank.extra.max_length: 1024` is passed to `CrossEncoder(max_length=...)` to cap input length (the RMU multilingual-upgrade spec governs this); an illegal value fails with a targeted error before any download. `sentence-transformers` is not a main dependency — a missing install raises a `RuntimeError` with the `pip install -e ".[rerank]"` hint.
- `llm` — LLM-backed scoring via `src/libs/reranker/llm_reranker.py`.
- `none` — `NoneReranker`, pass-through.

Fallback is two-channel by design (D6 spec): if the backend throws, `Reranker` returns the input in fusion order and sets `last_fallback=True`; if the backend reports an *internal* fallback (scorer exception inside `CrossEncoderReranker`), the wrapper passes that flag through. Unknown ids returned by a backend are defensively skipped. Either way the system answers with the pre-rerank ranking rather than failing — behaviorally identical to `backend=none`.

### Agentic third route

The third route is active only when an `agentic_retriever` is injected into `HybridSearch` **and** `agentic_search.enabled` is true; `tool_only` (the default trigger) never auto-fires, keeping the main path byte-identical to the non-agentic baseline. `fallback` triggers when the preliminary two-route RRF fusion's top score is below `trigger_score_threshold: 0.5` (an uncalibrated cross-encoder-logit placeholder — calibrate on a separate set, never on the golden eval set) or when result count is under `trigger_min_results: 1`. On trigger, the sirchmunk HTTP client runs with the query and `collection` filter, its results are fused in via `fuse_routes`, and `agentic_dedup.py` drops snippets overlapping ≥ 0.8 with chunk-level hits (chunks win; agentic snippets only fill gaps) then expands survivors toward `chunk_size` characters by reading host files through the `PathGuard` whitelist, fail-closed. Sidecar internals, FAST/DEEP modes, and collection isolation live in [Agentic search](features--agentic-search).

### Response building

`ResponseBuilder` (`src/core/response/response_builder.py`) turns final results into the MCP tool result: `content[0]` is always Markdown with `[1]`/`[2]` markers (400-char excerpts), `structuredContent.citations` carries the full structured entries (`id`, `source`, `page`, `chunk_id`, `text`, `score`, plus `section`/`line_start`/`line_end` for longdoc tree results). Empty results get a friendly suggestion message, not an empty array. `MultimodalAssembler` (`src/core/response/multimodal_assembler.py`) appends base64 `ImageContent` items for chunks whose `metadata.images` reference local files — purely additive, capped at 10 images, individual read failures skip with a warning.

## Integration points

- **MCP server** — `query_knowledge_hub` in `src/mcp_server/tools/` calls `HybridSearch` + `Reranker` + `ResponseBuilder`; the `agentic_search` tool registers separately when enabled.
- **Web UI / Chat** — `src/core/chat/` resolves the retrieval mode (see [Chat modes](features--chat-modes)) and calls this engine; trace stages (`query_processing`, `dense_retrieval`, `sparse_retrieval`, `fusion`, `rerank`, `hybrid`) render in the Query Traces page.
- **Indexes it reads** are built by ingestion — see [Ingestion pipeline](systems--ingestion-pipeline) for how Chroma and the BM25 JSON index get populated and kept in the same chunk_id space.
- **Sidecars** — sirchmunk for the agentic route, PageIndex for the chat longdoc route (separate path, see features/agentic-search.md).

## Entry points for modification

- `scripts/query.py` is the CLI/debug surface: `--query`, `--top-k`, `--collection`, `--verbose`, `--no-rerank`, `--agentic` (requires `agentic_search.enabled`, else exit code 2). It shares the core stack with the MCP tool; exit codes 0/1/2 for ok/retrieval-failure/usage-error.
- Adding a rerank backend: implement `BaseReranker` (`src/libs/reranker/base_reranker.py`), register with `RerankerFactory.register`, set `rerank.backend`. The `Reranker` wrapper needs no change — fallback and trace wiring are backend-agnostic.
- Tuning retrieval: `config/settings.yaml` `retrieval` section — `top_k_dense`, `top_k_sparse`, `top_k_final`, `rrf_k`; `rerank` section — `backend`, `model`, `top_m`, `extra.max_length`; `agentic_search` section — `enabled`, `trigger`, `trigger_score_threshold`, `trigger_min_results`.
- Changing the trigger math: `src/core/query_engine/agentic_trigger.py` is pure and offline-testable; keep the calibration discipline documented in its docstring.

## Key source files

| File | Role |
|---|---|
| `src/core/query_engine/hybrid_search.py` | Orchestrator: routes, trigger, fusion, dedup, post-filter, trace summary |
| `src/core/query_engine/fusion.py` | Pure RRF math + N-route fusion with payload priority |
| `src/core/query_engine/reranker.py` | Rerank orchestration, two-channel fallback, trace |
| `src/libs/reranker/cross_encoder_scorer.py` | Lazy `sentence-transformers` wrapper, `max_length` governance |
| `src/core/query_engine/agentic_trigger.py` | Third-route trigger strategies |
| `src/core/query_engine/agentic_dedup.py` | Overlap dedup + PathGuard-guarded snippet expansion |
| `src/core/response/response_builder.py` | MCP tool result + citation assembly |
| `src/core/types.py` | `Document` / `Chunk` / `ChunkRecord` / `ProcessedQuery` / `RetrievalResult` contracts |
| `config/settings.yaml` | `retrieval`, `rerank`, `agentic_search` knobs |
