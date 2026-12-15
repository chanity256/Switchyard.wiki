# Data models

Active contributors: chanity256

## Purpose

The single source of truth for in-memory contracts is `src/core/types.py`; the four storage backends and the trace log each have their own on-disk shape. All dataclasses implement `to_dict`/`from_dict`/`to_json`/`from_json` and tolerate unknown keys on deserialization for backward compatibility.

## Core dataclasses (`src/core/types.py`)

| Type | Fields | Notes |
|---|---|---|
| `ImageRef` | `id` (required), `path` (required), `text_offset` (0), `text_length` (0), `page`, `position` (dict) | One image inside `metadata.images`. `id` follows `{doc_hash}_{page}_{seq}` from `make_image_id`; `path` follows `data/images/{collection}/{image_id}.png`. Placeholder text in document bodies is `[IMAGE: {image_id}]` |
| `Document` | `id`, `text`, `metadata` (all required, validated in `__post_init__`) | Loader output; `metadata` must at least carry `source_path`, plus `images` when the document contains pictures |
| `Chunk` | `id`, `text`, `metadata`, `start_offset`, `end_offset`, `source_ref` | Splitter output; `metadata` inherits the document's (incl. `source_path`) plus `chunk_index`. `id` is deterministic: `{doc_id}_{index:04d}_{content_hash[:8]}` |
| `ChunkRecord` | `id`, `text`, `metadata`, `dense_vector`, `sparse_vector` | The storage/retrieval carrier: same `id` space as `Chunk` (idempotent upsert key), vectors filled by the encoders. `sparse_vector` is a `term -> weight` mapping |
| `ProcessedQuery` | `query`, `keywords`, `filters` | Query processor output; `keywords` feed `BM25Indexer.query()`, `filters` may carry `collection`/`doc_type`/`language` |
| `RetrievalResult` | `chunk_id`, `score`, `text`, `metadata` | One hit on the shared query-path contract; the score semantics (dense similarity, BM25, RRF, rerank) depend on the producing stage. Text is carried inline (all-in-one storage), so a hit needs no second lookup |

## Storage schemas

| Store | Location | Shape |
|---|---|---|
| Chroma (dense) | `data/db/chroma/` (`vector_store.persist_path`) | `chromadb.PersistentClient` with `get_or_create_collection`; one collection per backend instance, named `vector_store.collection` or a default; HNSW space from `vector_store.extra.distance` (cosine). Records: chunk id as key, dense vector, chunk text inline, full metadata (incl. `collection`, `source_path`). Written by `src/ingestion/storage/vector_upserter.py` in `ingestion.batch_size` batches |
| BM25 (sparse) | JSON file written by `src/ingestion/storage/bm25_indexer.py` (`BM25Indexer.save`) | Top-level `{version, k1, b, num_docs, total_length, terms}`; each term maps to `{idf, postings}` and each posting is `{chunk_id, tf, doc_length}`. Version mismatch or malformed entries raise `BM25IndexError`; incremental add/remove recomputes IDF |
| Image index | SQLite `data/db/image_index.db` (WAL, `busy_timeout=5000`), files under `data/images/{collection}/` | Table `image_index`: `image_id TEXT PRIMARY KEY, file_path TEXT NOT NULL, collection TEXT, doc_hash TEXT, page_num INTEGER, created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP`, indexes on `collection` and `doc_hash`. `image_id` with path separators fails fast (no directory escape); captions are not stored here — they live in chunk `metadata["image_captions"]` |
| Ingestion history | SQLite `data/db/ingestion_history.db`, table `ingestion_history_v2` (see `src/libs/loader/file_integrity.py`) | Columns: `source_path, collection, file_hash, status, failed_stage, parser_version, chunk_version, embedding_version, processed_at, error_msg`, primary key `(source_path, collection)`, indexes on `file_hash` and `status`. The legacy `ingestion_history` table (columns `file_hash, file_path, status, processed_at, error_msg`) is auto-migrated on open, with the old table preserved as `ingestion_history_legacy_backup`; migration failure raises rather than silently degrading |

## Trace JSONL record

`src/core/trace/persist.py` appends one JSON object per line (multi-process safe; write failures only warn — observability never breaks the main path). Files go to the configured `observability.log_file`: daily `logs/traces/traces-YYYY-MM-DD.jsonl` by default, or a single `.jsonl` file if the path ends in `.jsonl`.

| Field | Meaning |
|---|---|
| `trace_id` | Unique trace identifier |
| `trace_type` | `query` or `ingestion` |
| `started_at` / `finished_at` | ISO-8601 UTC timestamps |
| `total_elapsed_ms` | Total duration, set by `finish()` (idempotent) |
| `metadata` | Arbitrary context dict |
| `stages` | Ordered list of stage dicts; each has a name, `method`/`provider` fields that drive dynamic rendering in the Web UI trace pages, `elapsed_ms` (since the previous stage), and a free-form `details` dict. Consecutive same-kind image-storage puts are aggregated (TP series) |

## API schemas (`src/api/schemas/`)

Pydantic models for the FastAPI layer, one module per route family: `chat.py`, `collections.py`, `common.py`, `documents.py`, `health.py`, `images.py`, `overview.py`, `search.py`, `tasks.py`, `traces.py`. These are wire contracts only — business semantics stay in `src/core/` and the services layer in `src/observability/dashboard/services/` (services must not import the pipeline or core components directly).

## Related pages

- `configuration.md` — the config sections that parametrize these stores.
- `systems/pluggable-libs.md` — factories that instantiate the storage backends.
- `../applications/sidecars.md` — sidecar-side storage and indexing.
