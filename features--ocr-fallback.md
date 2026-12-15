# OCR fallback

Per-page OCR rescue for scanned PDFs during ingestion: pages whose text layer comes back empty are rasterized and recognized by a PaddleOCR sidecar, while text-layer pages pay zero overhead. Default off.

Active contributors: chanity256

## Purpose

Scanned PDFs yield no text from extraction, so chunks built from them are empty or useless. Rather than OCR-ing whole documents, Switchyard detects empty-text pages after extraction and backfills just those pages from OCR — and only replaces a page when OCR actually returns non-empty text.

## Directory layout

- `src/libs/ocr/` — pluggable backend package (contract, HTTP backend, fake, factory).
- `src/libs/loader/pdf_loader.py` — the PdfLoader OCR hook: page detection, backfill, metadata.
- `scripts/ocr/` — sidecar (PaddleOCR in its own `.venv-ocr` process), port 8586.

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| Contract | `src/libs/ocr/base_ocr.py` | `OcrPageResult`/`OcrBatchResult`, error hierarchy, `BaseOcrBackend` |
| HTTP backend | `src/libs/ocr/http_backend.py` | batched multipart POST, two-level error semantics |
| Fake backend | `src/libs/ocr/fake_backend.py` | deterministic offline test double |
| Factory | `src/libs/ocr/ocr_factory.py` | key `paddleocr_http` (sole production backend) |
| Loader hook | `src/libs/loader/pdf_loader.py` | `_should_ocr_page`, `_apply_ocr_backfill`, `last_ocr_stats` |
| Config | `src/core/settings.py::IngestionOcrConfig` | enabled/backend/base_url/token/timeout/dpi/lang/on_error |

## How it works

```mermaid
sequenceDiagram
    participant P as PdfLoader
    participant B as PaddleOcrHttpBackend
    participant S as ocr sidecar :8586
    P->>P: extract text per page (pypdf)
    P->>P: _should_ocr_page — empty/blank text layers only
    P->>B: ocr_pdf_pages(pdf, page_indices, dpi, lang)
    B->>B: slice sub-PDFs with pypdf (max_pages_per_request)
    B->>S: POST /api/v1/ocr/pages (multipart, Bearer token)
    S-->>B: per-page text + confidence
    B-->>P: OcrBatchResult (pages / failed_pages / errors)
    P->>P: replace hit pages with non-empty OCR text
```

### Trigger: per-page empty text

After extraction, `PdfLoader._should_ocr_page` decides per page whether the text layer is empty (with conservative treatment of malformed PDF objects — judged as having content and sent to OCR for confirmation rather than silently dropped). Zero triggered pages means `load()` returns the original text unchanged with no OCR metadata at all.

### Two-level error semantics

- **Globally unavailable** (`OcrUnavailableError`): connection refused, 401 auth failure, 502/503/504 (including the sidecar's `warming_up` 503). The backend stops all remaining batches immediately.
- **Batch-level failure** (`OcrTimeoutError` / `OcrResponseError`): timeout, 500 inference failure, malformed JSON, page-count mismatch, or other 4xx. Only that batch fails; subsequent batches continue.

Batch exceptions are never raised outward — they accumulate into `OcrBatchResult.failed_pages`/`errors`. The throw decision belongs to the caller: with `on_error="fail"` the `PdfLoader` re-raises the first error as-is; with `on_error="fallback"` (the resilient default behavior) failed pages keep their original text and a warning notes how many pages were not recovered.

### Size protection

Sub-PDFs are capped at 50 MB client-side (`DEFAULT_MAX_UPLOAD_BYTES`, matching the sidecar's `OCR_MAX_UPLOAD_BYTES`). Scanned PDFs that hang all images on a shared `/Resources` can make `PdfWriter` drag the whole book's images into every sub-PDF; oversized batches are re-sliced per single page, and a single page still over the limit counts as a batch-level failure without sending a request. Error messages never contain `api_token`.

### Red line

The main venv never `import paddleocr`, `paddle`, or `pypdfium2` (enforced by `scripts/check_redlines.py` rule `no-paddleocr-import`). It uses only `pypdf` for sub-PDF slicing and `httpx` for transport; all real recognition runs in the sidecar's separate venv process. This keeps heavy native ML dependencies out of the main environment entirely.

## Default off

`ingestion.ocr.enabled` defaults to `false` in `src/core/settings.py`; enable it per config when your corpus contains scans, and start the ocr sidecar (`scripts/ocr/start_sidecar.sh`). With the flag on but the sidecar down, ingestion still succeeds — globally-unavailable errors degrade to the fallback behavior with failed pages keeping original text.

## Integration points

- Ingestion pipeline: OCR metadata (`ocr_applied`, `ocr_pages`, `ocr_engine`, optional `ocr_avg_confidence`) is merged into document metadata; see `docs/frozen/21_PDF_SCAN_OCR_FALLBACK_SPEC_frozen.md`.
- Sidecar lifecycle and `.env-ocr`: [../applications/sidecars.md](applications--sidecars).
- Dual registration: `.pdf` is registered in both `src/ingestion/pipeline.py` and `scripts/ingest.py` (drift-guard locked).

## Entry points for modification

- New OCR backend: subclass `BaseOcrBackend` and register in `src/libs/ocr/ocr_factory.py`; keep the no-raise contract (batch failures into the result, not exceptions).
- Trigger/threshold tuning: `_should_ocr_page` and `IngestionOcrConfig`; read the OCR spec first — the read-guard hook requires it.
- Sidecar serving behavior (DPI, language, warmup): `scripts/ocr/server.py`.

## Key source files

| File | Purpose |
|---|---|
| `src/libs/ocr/base_ocr.py` | contract + error semantics (D2) |
| `src/libs/ocr/http_backend.py` | batched HTTP OCR with slicing and size caps |
| `src/libs/loader/pdf_loader.py` | empty-page detection, backfill, stats |
| `scripts/ocr/` | PaddleOCR sidecar (:8586, separate venv) |
