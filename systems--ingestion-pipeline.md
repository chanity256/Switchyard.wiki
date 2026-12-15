# Ingestion pipeline

Active contributors: chanity256

## Purpose

The ingestion subsystem is the write path of Switchyard: it takes a file (PDF, Markdown, or any markitdown-supported office/HTML format), splits it into chunks, enriches them, encodes them into dense vectors and BM25 statistics, and persists everything across four stores. It is designed around incremental idempotence — re-ingesting an unchanged file is a no-op — and around versioned replacement: ingesting a changed file cleanly purges the old version's chunks, index postings, and images before writing the new ones.

## Directory layout

- `src/ingestion/pipeline.py` — `IngestionPipeline`, the stage orchestrator (~880 lines)
- `src/ingestion/document_manager.py` — `DocumentManager`, cross-store deletion and rollback coordination
- `src/ingestion/chunking/document_chunker.py` — `Document → list[Chunk]` splitter
- `src/ingestion/transform/` — `base_transform.py`, `chunk_refiner.py`, `metadata_enricher.py`, `image_captioner.py`
- `src/ingestion/embedding/` — `dense_encoder.py`, `sparse_encoder.py` (BM25 stats), `batch_processor.py`
- `src/ingestion/storage/` — `vector_upserter.py` (Chroma), `bm25_indexer.py` (JSON index), `image_storage.py` (files + SQLite index)
- `src/ingestion/errors.py` — retry classification (`is_retryable`) and backoff (`compute_backoff`)
- `src/libs/loader/` — `base_loader.py`, `pdf_loader.py`, `markdown_loader.py`, `markitdown_loader.py`, `file_integrity.py`
- `scripts/ingest.py` — CLI: ingest, sync, prune, retry-failed modes

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `IngestionPipeline` | `src/ingestion/pipeline.py` | Orchestrates stages; all 12 components injectable, lazily built from `Settings` on first `run()` |
| `IngestionResult` | `src/ingestion/pipeline.py` | Per-file outcome: `success` / `skipped`, chunk/image/write counts, `trace_id`, `elapsed_ms` |
| `DocumentManager` | `src/ingestion/document_manager.py` | `delete_document`, `prepare_version_replacement`, `rollback_ingestion` over the four stores |
| `BaseLoader` | `src/libs/loader/base_loader.py` | File → `Document` (text + `image_refs`); routed by extension |
| `FileIntegrityChecker` / `SQLiteIntegrityChecker` | `src/libs/loader/file_integrity.py` | SHA256 + per-`(source_path, collection)` history table (`ingestion_history_v2`), the incremental-skip basis |
| `BaseTransform` | `src/ingestion/transform/base_transform.py` | `transform(chunks, trace) -> chunks`; three implementations run in fixed order |
| `BatchProcessor` | `src/ingestion/embedding/batch_processor.py` | Splits chunks into batches (`ingestion.batch_size`), drives both encoders |
| `VectorUpserter` / `BM25Indexer` / `ImageStorage` | `src/ingestion/storage/` | The three write targets; Chroma upsert is idempotent on `chunk.id` |

## How it works

`IngestionPipeline.run(source_path, collection)` executes seven steps, each wrapped so failures carry a stage name in `IngestionPipelineError` and are recorded as a trace stage:

```mermaid
flowchart TD
    A[integrity: SHA256 + history lookup] -->|unchanged, not force| S[return skipped]
    A -->|new or changed| L[load: extension-routed loader]
    L --> SP[split: DocumentChunker + collection tag on each chunk]
    SP --> T[transform: ChunkRefiner → MetadataEnricher → ImageCaptioner; empty chunks dropped]
    T --> E[embed: BatchProcessor drives DenseEncoder + SparseEncoder with retry]
    E --> V{version replacement needed?}
    V -->|old hash differs| P[DocumentManager.prepare_version_replacement: purge old hashes]
    V -->|no| ST
    P --> ST[store: BM25 add+save → Chroma upsert → image registration]
    ST -->|failure| R[DocumentManager.rollback_ingestion on touched stores]
    ST --> MS[mark_success in history table with version tags]
    R --> F[mark_failed in history table]
    E -->|failure| F
```

Stage notes:

- **integrity** — computes the file's SHA256 and consults the history keyed on `(source_path, collection)`. An identical hash short-circuits the whole run with status `skipped`; `force=True` bypasses the check (idempotent replacement, since Chroma upsert and BM25 add both key on `chunk.id`/`doc_hash`).
- **load** — `_resolve_loader` routes by extension: `.pdf` → `PdfLoader` (with an `images_root` for extracted page images), DOCX/PPTX/XLSX/HTML → `MarkitdownLoader`, `.md`/`.markdown` → `MarkdownLoader`. Markdown is special-cased: its `vault_root` (the base for resolving relative image links) depends on the source file's directory, so instances are not cached per extension.
- **split** — `DocumentChunker` produces chunks; the pipeline stamps `collection` into every chunk's metadata, which is how retrieval filters per collection later.
- **transform** — three fixed steps: `ChunkRefiner` (rule-based page-noise cleanup, optional LLM rewrite via `ingestion.chunk_refiner.use_llm`), `MetadataEnricher` (rule mode default; optional LLM via `ingestion.metadata_enricher.use_llm`), `ImageCaptioner` (LLM captions for image refs; degrades gracefully without a model). LLM failures degrade inside the component — they never hit the retry channel. After transforms, whitespace-only chunks are dropped (a bare page-number chunk like `"56"` can be emptied by the refiner and would otherwise be rejected by the embedding client).
- **embed** — dense vectors and sparse BM25 statistics run as two batched passes over `BatchProcessor`, with progress reported per batch.
- **store** — fixed order: BM25 incremental add + save (the in-memory index is `load()`-ed from disk first so a save never clobbers the full index with a partial one), then idempotent Chroma upsert, then image registration into `ImageStorage` keyed by `doc_hash`. A `touched` set tracks which stores received writes; if the stage fails partway, `_rollback_store` calls `DocumentManager.rollback_ingestion` for exactly those stores.
- **bookkeeping** — `mark_success` or `mark_failed` updates the history record with `failed_stage` and version tags; every failure also lands in the trace as an `error` stage.

### Deletion coordination

`DocumentManager` (`src/ingestion/document_manager.py`) is the only component that touches all four stores together. `_purge` runs in the fixed order BM25 → Chroma → images, leaving the history table last (or untouched), because the history record is the "does this exist" baseline. A subtlety: BM25 postings and image files are keyed by `doc_hash` only, without collection, so a hash still referenced by another `(source_path, collection)` pair in Chroma is skipped during purge — this prevents one collection's delete from destroying another's data. `delete_document` iterates **all** doc_hashes found for the scope (multiple generations can coexist), `prepare_version_replacement` purges every hash except the incoming one, and `rollback_ingestion` reverts a failed store write by `doc_hash`. `source_referenced` supports the delete chain in the API: a file on disk may only be removed once no collection's chunks reference it.

### Incremental skip and version policy

Skip and replacement are both keyed on `(source_path, collection)`, not hash alone — the same file ingested into two collections is stored twice. When the history record's hash differs from the current one, the old version is purged before any new writes. History records also carry version tags resolved by `resolve_ingestion_versions` in `src/core/settings.py`: `parser_version` (the actual loader class name when `auto`, with OCR variants `PdfLoader+ocr` / `PdfLoader+ocr_fallback`), `chunk_version` (`{splitter}/{chunk_size}/{chunk_overlap}/refine={llm|rule}`), and `embedding_version` (`{provider}/{model}/{dimensions}`). The `ingestion.version_policy.on_embedding_mismatch` setting (`stale` default, or `rebuild`) governs what happens when stored embeddings were produced under a different `embedding_version`.

### Retry policy

Retry applies only to the `embed` and `store` stages (`RETRYABLE_STAGES` in `src/ingestion/errors.py`); `integrity`/`load`/`split` are deterministic, so their failures are never retried. `is_retryable` classifies along the exception chain: timeouts, connection errors, HTTP 5xx/429, and SQLite `database is locked` are retryable; missing files, `ConfigError`, other 4xx, and unknown exceptions are not (conservative default). Backoff is `initial × multiplier^(n-1)` with uniform jitter, capped at `MAX_BACKOFF_S = 30s`, driven by `ingestion.retry` (`max_attempts` default 1, `initial_backoff_s` 2.0, `backoff_multiplier` 2.0). The `sleep` and `random_fn` are injectable for deterministic tests.

### Dual registration

Supported extensions are declared in both `src/ingestion/pipeline.py` (`_SUPPORTED_EXTENSIONS`) and `scripts/ingest.py` (`SUPPORTED_EXTENSIONS`), locked together by a drift-guard test in `tests/unit/test_ingestion_loader_routing.py`. Adding a format requires updating both, plus the loader routing in `_resolve_loader`.

### OCR fallback hook

When `ingestion.ocr.enabled` is true, `_build_pdf_loader` attaches an OCR backend (built via `OcrFactory` — a zero-IO HTTP transport to the ocr sidecar at `:8586`) to `PdfLoader`. If text extraction yields too little text, the loader OCRs pages and falls back per page. The pipeline reads `loader.last_ocr_stats`, records sanitized counters (no page text, no credentials) in the load-stage trace, logs a warning when `fallback_used` with the instruction to start the sidecar and re-ingest with `--force`, and bumps the parser version tag accordingly. Details live in [OCR fallback](features--ocr-fallback).

## Integration points

- **CLI** — `scripts/ingest.py` is the primary entry: single file/directory ingest, `--sync` (diff directory against history: ingest new/changed, prune vanished), `--prune` (delete-only), `--retry-failed` (re-run `status=failed` history records), `--dry-run` planning, and `--force`. Exit codes: 0 = all succeeded or skipped, 1 = any file failed, 2 = argument error. See [CLI](applications--cli).
- **API** — `src/api/routes/ingestion.py` and the ingestion-manager page drive the same pipeline; background tasks go through `src/api/tasks.py`. Deletion goes through `DocumentManager.delete_document` with the `source_referenced` guard.
- **Traces** — every run produces a `TraceContext` of type ingestion, persisted via `persist_trace` to the daily JSONL file; stage details include chunk counts, attempt counts, OCR stats, and rollback outcomes. See [Observability](systems--observability).
- **Retrieval** — chunks land with `collection` and `source_path` metadata that the query engine filters on; `embedding_version` mismatches surface as staleness warnings there.
- **Pluggability** — loaders, vector stores, encoders, and the LLM behind transforms are all factory-built from `config/settings.yaml`; swapping backends is a config change. See [Pluggable libs](systems--pluggable-libs).

## Entry points for modification

- New file format: extend the loader routing in `_resolve_loader` (`src/ingestion/pipeline.py`), add the loader under `src/libs/loader/`, and update both extension registries (drift guard will fail otherwise).
- New enrichment step: subclass `BaseTransform` in `src/ingestion/transform/` and insert it into the `transforms` tuple in `run()`.
- Storage changes: `src/ingestion/storage/` plus the corresponding purge arm in `DocumentManager._purge`; keep the BM25-before-save `load()` discipline in mind.
- Retry/backoff behavior: `src/ingestion/errors.py` and the `ingestion.retry` section of `src/core/settings.py`.
- Before editing any of this, read `docs/frozen/04_INGESTION_ROBUSTNESS_SPEC_frozen.md` (incremental skip, version replacement, rollback, retry semantics) and, for the PDF/OCR path, `docs/frozen/21_PDF_SCAN_OCR_FALLBACK_SPEC_frozen.md` — the project's read-guard hook enforces this.

## Key source files

| File | Contents |
|---|---|
| `src/ingestion/pipeline.py` | `IngestionPipeline.run`, loader routing, retry wrapper, rollback, version tags |
| `src/ingestion/document_manager.py` | Cross-store delete / version replacement / rollback |
| `src/ingestion/errors.py` | `is_retryable`, `compute_backoff`, stage retryability sets |
| `src/ingestion/chunking/document_chunker.py` | `DocumentChunker` |
| `src/ingestion/transform/chunk_refiner.py` | Rule cleanup + optional LLM rewrite |
| `src/ingestion/transform/metadata_enricher.py` | Chunk metadata enrichment (rule/LLM) |
| `src/ingestion/transform/image_captioner.py` | Image caption transform |
| `src/ingestion/embedding/dense_encoder.py` | Dense vector encoding |
| `src/ingestion/embedding/sparse_encoder.py` | BM25 statistics (tokenization drift-guarded against the query side) |
| `src/ingestion/embedding/batch_processor.py` | Batched encoder driver |
| `src/ingestion/storage/vector_upserter.py` | Idempotent Chroma writer |
| `src/ingestion/storage/bm25_indexer.py` | JSON-persisted inverted index |
| `src/ingestion/storage/image_storage.py` | Image files + `data/db/image_index.db` |
| `src/libs/loader/pdf_loader.py` | PDF extraction, image refs, OCR fallback wiring |
| `src/libs/loader/markdown_loader.py` | Markdown/Obsidian loader with `vault_root` image resolution |
| `src/libs/loader/markitdown_loader.py` | DOCX/PPTX/XLSX/HTML via markitdown |
| `src/libs/loader/file_integrity.py` | SHA256 history, skip/replace/mark_failed |
| `scripts/ingest.py` | CLI modes, sync diff/prune logic, exit codes |
