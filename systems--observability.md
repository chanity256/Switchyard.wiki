# Observability

Active contributors: chanity256

## Purpose

Switchyard treats observability as a first-class subsystem: every ingestion run and query produces a JSONL trace, application logs are layered and split by day, and the Web UI renders all of it. One rule governs the whole layer: observability is a side-channel — persistence failures are logged as warnings and never break the main pipeline.

## Directory layout

```
src/observability/
├── log_files.py        # pure path helpers: RAG_LOG_ROOT, daily naming, retention
├── logger.py           # app logging setup, JSON formatter, DailyFileHandler
├── dashboard/          # shared service layer for API routes (+ pages)
│   └── services/       # config/data/evaluation/ingestion/query/search/trace/chat
└── evaluation/         # eval runners and RAGAS bridge (see features/evaluation.md)
src/core/trace/         # TraceContext, TraceCollector, persist
```

## How it works

### TraceContext: the request-scoped trace

`src/core/trace/trace_context.py` defines `TraceContext`, an explicitly-called, low-intrusion tracing object. A trace carries `trace_id`, `trace_type` (`"query"` or `"ingestion"`), metadata, and an ordered stage list. `record_stage(stage, **data)` stamps each stage with `elapsed_ms` measured from the previous stage (callers can override with their own more precise timing); `finish()` computes `total_elapsed_ms` idempotently; `to_dict()` yields a JSON-serializable dict.

Two TP-series refinements live here:

- **Image-put aggregation (TP1)**: consecutive `storage`/`image_storage`/`action=put` stage records are merged in place — images, replaced_images, and elapsed times are summed and the record is marked `aggregated` — so a document with many images produces one bounded trace entry instead of hundreds.
- Stage data includes `method` and `provider` fields (which backend served a stage). The Web UI uses these to render trace stages dynamically — new backends show up in trace pages without frontend changes.

### Persistence: daily JSONL files

`src/core/trace/persist.py` provides `persist_trace()`, the shared write path for Dashboard, CLI, and MCP. It finishes the trace and appends one JSON line per trace. The destination is resolved by `src/observability/log_files.py`:

- A path ending in `.jsonl` is a single file (legacy semantics).
- Otherwise it is a directory and traces go to `logs/traces/traces-YYYY-MM-DD.jsonl` — one file per local day, so humans can browse by "today/yesterday" without UTC conversion.

Appends are line-atomic with no renames, making concurrent multi-process writes safe. `TraceCollector` (`src/core/trace/trace_collector.py`) is the alternative entry: it finishes, keeps an in-memory list for tests, and writes via `observability.logger.write_trace`. Both paths swallow and warn on write failures.

`log_files.py` is deliberately pure: `resolve_log_path()` honors `RAG_LOG_ROOT` (relative paths resolve against it; without it, paths anchor to the project root via `src/core/project_root.py`, not cwd), and `cleanup_expired()` deletes only strictly-matched `<prefix>-YYYY-MM-DD<suffix>` files older than the retention window, skipping failures silently.

### Application logging

`src/observability/logger.py` layers logging per `docs/frozen/07_LOGGING_SPEC_frozen.md`: `get_logger()` for the shared namespaced logger, a `JSONFormatter` for structured records, and `DailyFileHandler` which rolls files at local-midnight boundaries. `setup_app_logging()` and `setup_cli_logging()` are the process-entry configurators. The MCP server is a special case: stdout carries only JSON-RPC, so all its logging is forced to stderr (asserted line-by-line in e2e tests).

### Test isolation with RAG_LOG_ROOT

Setting `RAG_LOG_ROOT` redirects all relative log/trace paths into a temp directory, so the test suite never touches the repository's real `logs/`. Combined with injectable trace writers and fake LLM/embedding backends, every unit/integration test is offline and deterministic.

### Trace performance work (TP series)

Per `docs/frozen/28_TRACE_PERF_SPEC_frozen.md`, huge real-world traces made the trace pages slow. Three coordinated fixes landed:

1. **TP1 write-side aggregation** — consecutive image-put records merged at `TraceContext` level (above).
2. **TP2 bounded detail API** — `src/api/routes/traces.py` caps detail stage returns at `_DETAIL_STAGE_LIMIT = 200` entries (first 200), with paginated record listing (`limit` 1–500).
3. **TP3 bounded frontend rendering** — the `StageList` component and both trace pages render lazily instead of materializing everything.

Historical JSONL files are not migrated; the fixes apply at write and read time.

### Dashboard services: the shared service layer

`src/observability/dashboard/services/` holds the service layer (`trace_service.py`, `search_service.py`, `ingestion_service.py`, `evaluation_service.py`, `chat_retrievers.py`, etc.) shared by API routes in `src/api/routes/` and dashboard pages. The discipline: services never import the Pipeline or core components directly — they go through factories and assembly points. This keeps route handlers thin and gives the Web UI one place to fake components in tests. Trace reads specifically flow through `trace_service.py` → `src/api/routes/traces.py`.

## Integration points

- **Ingestion pipeline** records loader/splitter/transform/embed/storage stages — see [Ingestion pipeline](systems--ingestion-pipeline).
- **Query engine** records preprocessing, recall, fusion, rerank stages — see [Query engine](systems--query-engine).
- **Web UI trace pages** (Ingestion Traces, Query Traces) render the JSONL data; see [Web UI](applications--web-ui).
- **Evaluation** writes its own traces and reuses the assembly layer — see [Evaluation](features--evaluation).

## Entry points for modification

- New stage instrumentation: call `trace.record_stage()` with `method`/`provider` in the stage data; the UI picks it up automatically.
- Changing trace file semantics: read `docs/frozen/07_LOGGING_SPEC_frozen.md` first — path rules, daily split, and retention are all spec'd (see also §7.1 implementation deviations).
- Touching trace read paths or the stage limit: read `docs/frozen/28_TRACE_PERF_SPEC_frozen.md` first; existing test semantics around `_DETAIL_STAGE_LIMIT` and put-aggregation must not regress.

## Key source files

| File | Role |
|---|---|
| `src/core/trace/trace_context.py` | TraceContext, stage timing, image-put aggregation |
| `src/core/trace/persist.py` | Shared JSONL write path (Dashboard/CLI/MCP) |
| `src/core/trace/trace_collector.py` | In-memory collection + legacy write path |
| `src/observability/log_files.py` | `RAG_LOG_ROOT`, daily naming, retention cleanup |
| `src/observability/logger.py` | App logging, JSON formatter, `DailyFileHandler` |
| `src/observability/dashboard/services/trace_service.py` | Trace reads for the API layer |
| `src/api/routes/traces.py` | Trace endpoints with 200-stage detail bound |
