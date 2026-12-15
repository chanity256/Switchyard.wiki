# Systems

Active contributors: chanity256

This section covers the runtime machinery of Switchyard: how documents flow in, how queries get answered, how pluggable backends are wired, and how everything is traced and logged.

## Pages

- [Ingestion pipeline](systems--ingestion-pipeline) — the Loader → Splitter → Transform → Embed → Upsert pipeline in `src/ingestion/`, with SHA256 incremental skipping, cross-store deletion, and OCR fallback for scanned PDFs. This is the write path that fills all four storage backends.

- [Query engine](systems--query-engine) — the read path in `src/core/query_engine/`: query preprocessing, dense + BM25 dual recall, RRF fusion, optional rerank, and the optional agentic third route orchestrated by `src/core/query_engine/hybrid_search.py`.

- [Pluggable libs](systems--pluggable-libs) — the `src/libs/` abstraction layer: one `Base*` abstract plus a factory per component class, config-driven assembly through `config/settings.yaml`, optional dependency groups, and the HTTP-backend pattern that keeps heavy sidecar dependencies out of the main venv.

- [Observability](systems--observability) — TraceContext JSONL traces written daily to `logs/traces/traces-YYYY-MM-DD.jsonl`, layered logging with `RAG_LOG_ROOT` test isolation, and the dashboard services layer shared by API routes.

## Where this sits

Systems consume configuration from `src/core/settings.py` and are assembled at startup; the two big consumers are the ingestion and query pipelines linked above. For the overall layered architecture, see [Architecture](overview--architecture); for why certain red lines exist (sidecar isolation, offline tests), see [Design decisions](background--design-decisions).
