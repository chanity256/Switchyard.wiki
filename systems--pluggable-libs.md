# Pluggable libs

Active contributors: chanity256

## Purpose

`src/libs/` is the pluggable abstraction layer that lets Switchyard swap any external backend — LLM, embedding model, vector store, reranker, sidecar search engine — by editing `config/settings.yaml` instead of touching business code. Every component class follows the same pattern: one abstract base class defining the contract, backend implementations registered into a factory via a decorator, and a `create(settings)` entry point that routes on the configured backend name.

## Directory layout

```
src/libs/
├── llm/               # LLM providers (OpenAI/Azure, Ollama, fakes)
├── embedding/         # dense + sparse encoders
├── splitter/          # text chunking backends
├── loader/            # document loaders (PDF, markdown, markitdown formats)
├── vector_store/      # Chroma and fakes
├── reranker/          # none / cross_encoder / llm rerankers
├── evaluator/         # evaluation backends (custom, RAGAS)
├── agentic_search/    # sirchmunk sidecar HTTP client
├── mode_router/       # auto retrieval-mode decision
├── tree_search/       # PageIndex longdoc tree retrieval client
└── ocr/               # scanned-PDF OCR sidecar client
```

## Key abstractions

| Abstraction | Contract | Factory | Notes |
|---|---|---|---|
| Reranker | `src/libs/reranker/base_reranker.py` | `src/libs/reranker/reranker_factory.py` | `NoneReranker` registered for `backend=none` as safe fallback |
| Embedding | `src/libs/embedding/base_embedding.py` | `src/libs/embedding/embedding_factory.py` | provider routing on `settings.embedding.provider` |
| Agentic search | `src/libs/agentic_search/base_agentic_search.py` | `src/libs/agentic_search/agentic_search_factory.py` | HTTP backend registers as `sirchmunk_http` |
| Tree search | `src/libs/tree_search/base_tree_search.py` | `src/libs/tree_search/tree_search_factory.py` | PageIndex sidecar, plus a `fake_backend.py` for offline tests |

## How it works

### The factory pattern

Each factory keeps a class-level `_registry` mapping backend names to constructors. Implementations self-register at import time:

```python
@AgenticSearchFactory.register("sirchmunk_http")
class SirchmunkHttpBackend(BaseAgenticSearch): ...
```

`create(settings)` looks up `settings.<component>.backend` (or `.provider`), raises a readable error on an unknown name (without leaking sensitive config), and calls the registered constructor with that component's config object. The reranker factory is a clean worked example: `src/libs/reranker/base_reranker.py` defines `RerankCandidate` (the data contract) and `BaseReranker.rerank(query, candidates)`, and `NoneReranker` is always registered so a rerank failure or `backend=none` degrades to "keep fused order" rather than an error.

### Config-driven assembly

`src/core/settings.py` (a large dataclass config with fail-fast validation) parses `config/settings.yaml`. Every factory reads its slice — `settings.rerank.backend`, `settings.embedding.provider`, `settings.agentic_search.*` — so switching backends is a config change. Missing config falls back to defaults; illegal values fail fast at startup.

### Component list

- **llm** — chat/completion providers used by answer generation and LLM rerank.
- **embedding** — dense vector encoders (and the sparse BM25 side lives in the ingestion embed stage).
- **splitter** — chunking strategies fed by loaders.
- **loader** — format-specific document loading: PDF (with OCR fallback), markdown/Obsidian, and general formats via markitdown.
- **vector_store** — Chroma-backed dense storage; fakes for tests.
- **reranker** — cross-encoder (`BAAI/bge-reranker-v2-m3`), LLM-based, or none.
- **evaluator** — RAG evaluation backends; RAGAS behind the `[eval]` extra, see [Evaluation](features--evaluation).
- **agentic_search** — sirchmunk sidecar client (FAST/DEEP agentic retrieval).
- **mode_router** — decides auto retrieval mode via a decision model called over HTTP only.
- **tree_search** — PageIndex tree retrieval for long documents.
- **ocr** — PaddleOCR sidecar client for scanned PDFs.

### Optional dependency groups and graceful degradation

Heavy dependencies live in optional groups in `pyproject.toml`, never in the main install:

- `[rerank]` — `sentence-transformers` (pulls ~2 GB of torch); not installed in CI (socket-disabled, no torch).
- `[eval]` — `ragas==0.4.4`; when missing, the RAGAS evaluator is blocked by an availability pre-check before running rather than crashing mid-run.
- `[ingest-formats]` — `markitdown[docx,pptx,xlsx]` for DOCX/PPTX/XLSX/HTML ingestion.

The degradation contract: an uninstalled backend raises a clear `RuntimeError` at point of use (e.g. cross_encoder on first rerank) and callers fall back to the previous stage's ranking — behaviorally identical to `backend=none`.

### The HTTP-backend pattern for sidecars

Three components (agentic_search, tree_search, ocr) are sidecar clients. The red line: the main venv never imports the sidecar's library (`sirchmunk`, `paddleocr`, `pypdfium2`); all coupling is confined to a single HTTP backend file per sidecar:

- `src/libs/agentic_search/http_backend.py` — sync `httpx` POST to the sirchmunk sidecar with Bearer auth, plus SSE streaming (`search_stream`) for Dashboard DEEP mode. Errors are typed: timeout → `AgenticSearchTimeoutError`, transport/HTTP errors → `AgenticSearchBackendError`, malformed responses → `AgenticSearchResponseError`.
- `src/libs/tree_search/http_backend.py` — same shape for the PageIndex sidecar (`:8585`).

Both accept an injectable `transport` so offline tests use `httpx.MockTransport` with zero network; real-sidecar smoke tests are gated behind `RAG_AGENTIC_INTEGRATION=1`. Sidecars run in separate venvs as separate loopback-only processes; see [Design decisions](background--design-decisions) for why.

## Integration points

- **Ingestion pipeline** consumes loader, splitter, embedding, vector_store, ocr — see [Ingestion pipeline](systems--ingestion-pipeline).
- **Query engine** consumes llm, embedding, reranker, agentic_search, tree_search, mode_router — see [Query engine](systems--query-engine).
- **Web UI / API** reaches retrieval only through service layers that assemble these components; capabilities like `agentic_search.enabled` surface in `src/api/chat_wiring.py`.
- **MCP server** registers the `agentic_search` tool only when `agentic_search.enabled` is true in config.

## Entry points for modification

- Adding a backend for an existing component: implement the `Base*` contract, register with the factory decorator, and document the config keys.
- Adding a new sidecar: copy the HTTP-backend pattern — one file owning all wire-format knowledge, typed errors, injectable transport.
- Changing config schema: edit `src/core/settings.py` dataclasses and `config/settings.yaml` together; validation is fail-fast.

## Key source files

| File | Role |
|---|---|
| `src/libs/reranker/base_reranker.py` | Reranker contract + `NoneReranker` fallback |
| `src/libs/reranker/reranker_factory.py` | Registry + backend routing |
| `src/libs/embedding/embedding_factory.py` | Same pattern, provider routing |
| `src/libs/agentic_search/http_backend.py` | Sirchmunk sidecar HTTP client (sync + SSE) |
| `src/libs/tree_search/http_backend.py` | PageIndex sidecar HTTP client |
| `src/core/settings.py` | Dataclass config, fail-fast validation |
| `config/settings.yaml` | Backend selection, all `enabled` flags |
