# Architecture

Switchyard is a layered modular monolith with pluggable backends. Dependencies flow strictly top-down: the MCP and API layers sit on the core, the core sits on ingestion and the libs abstraction layer, and observability wraps everything. The authoritative source is `docs/frozen/01_DEV_SPEC_frozen.md` §5.1.

```mermaid
graph TD
    subgraph Clients
        MCP["MCP clients (Copilot, Claude)"]
        Browser["Browser (Web UI)"]
        CLI["CLI scripts"]
    end

    subgraph Entry layers
        MCPServer["src/mcp_server/ — stdio JSON-RPC"]
        FastAPI["src/api/ — FastAPI REST + WS"]
    end

    subgraph Core
        QE["src/core/query_engine/ — hybrid search"]
        Chat["src/core/chat/ — chat engine"]
        Settings["src/core/settings.py"]
        Types["src/core/types.py"]
    end

    subgraph Pipeline
        Ingest["src/ingestion/ — load → split → transform → embed → upsert"]
    end

    subgraph Libs["src/libs/ — pluggable backends"]
        LLM["llm / embedding / reranker"]
        Store["vector_store / splitter / loader"]
        Agentic["agentic_search (HTTP)"]
        Tree["tree_search (HTTP)"]
        OCR["ocr (HTTP)"]
    end

    subgraph Storage
        Chroma["Chroma (data/db/chroma/)"]
        BM25["BM25 JSON index"]
        ImgIdx["image SQLite"]
        Hist["ingestion history SQLite"]
    end

    subgraph Sidecars["Sidecar processes (separate venvs)"]
        Sirchmunk["sirchmunk :8584"]
        PageIndex["pageindex :8585"]
        PaddleOCR["ocr :8586"]
    end

    Obs["src/observability/ — JSONL traces, logs, evaluation"]

    MCP --> MCPServer
    Browser --> FastAPI
    CLI --> Ingest
    CLI --> QE
    MCPServer --> QE
    MCPServer --> Agentic
    FastAPI --> Chat
    Chat --> QE
    Chat --> Tree
    QE --> LLM
    QE --> Store
    Ingest --> LLM
    Ingest --> OCR
    Ingest --> Chroma
    Ingest --> BM25
    Ingest --> ImgIdx
    Ingest --> Hist
    QE --> Chroma
    QE --> BM25
    Agentic --> Sirchmunk
    Tree --> PageIndex
    OCR --> PaddleOCR
    MCPServer --> Obs
    FastAPI --> Obs
    Ingest --> Obs
```

## Layers

### Entry layers

- `src/mcp_server/` exposes three tools (`query_knowledge_hub`, `list_collections`, `get_document_summary`) plus `agentic_search` when `agentic_search.enabled` is true. The protocol handler speaks MCP 2025-06-18 JSON-RPC over stdio; stdout carries nothing but JSON-RPC, and e2e tests assert this line by line.
- `src/api/` is the Web UI backend: `app.py` mounts routers from `src/api/routes/` (chat, collections, documents, evaluations, health, images, ingestion, overview, search, tasks, traces), validates payloads with `src/api/schemas/`, and gates non-loopback access behind `RAG_API_TOKEN` in `src/api/security.py`. `src/api/tasks.py` runs background jobs (ingestion, evaluation) that the frontend polls.
- `scripts/` hosts CLI entry points: `ingest.py`, `query.py`, `evaluate.py`, `start_api.py` (which serves the Web UI and manages sidecars), plus benchmark and maintenance tools.

### Core

- `src/core/query_engine/` runs the retrieval path: `query_processor.py` normalizes the query, `dense_retriever.py` and `sparse_retriever.py` fetch candidates, `fusion.py` merges them with RRF, `reranker.py` optionally reorders with a cross-encoder or LLM, and `hybrid_search.py` orchestrates it all, including an optional agentic third route (`agentic_trigger.py`, `agentic_dedup.py`). `src/core/response/` builds cited answers and assembles multimodal results.
- `src/core/chat/` handles multi-turn chat: `engine.py` resolves the retrieval mode (hybrid, agentic fast/deep, auto via mode router, longdoc tree search), `retriever.py` fetches evidence, `answer_generator.py` produces grounded answers, and `session_store.py` persists sessions.
- `src/core/settings.py` (1,573 lines) defines the dataclass config tree, loads `config/settings.yaml`, validates it fail-fast, and fills defaults for missing keys.
- `src/core/project_root.py` anchors all relative data paths to the project root (not the CWD), overridable with `RAG_PROJECT_ROOT`.

### Ingestion

`src/ingestion/pipeline.py` chains Loader → Splitter (`chunking/document_chunker.py`) → Transforms (`transform/`: chunk_refiner, metadata_enricher, image_captioner) → Embedding (`embedding/`: dense_encoder, sparse_encoder) → Storage (`storage/`: vector_upserter, bm25_indexer, image_storage). `document_manager.py` coordinates deletion across all four stores. Incremental ingest keys on SHA256 per `(source_path, collection)`. Loader implementations live in `src/libs/loader/` (pdf_loader with OCR fallback hooks, markdown_loader with Obsidian awareness, markitdown for office formats).

### Pluggable libs

Each component class in `src/libs/` follows the same shape: an abstract `Base*` class plus a factory function, selected by `config/settings.yaml`. Swapping OpenAI for Ollama embeddings, or none for cross-encoder reranking, is a config change with no business-code edits. Cross-cutting optional capabilities (agentic_search, mode_router, tree_search, ocr) are also libs, each with an HTTP backend that talks to its sidecar process.

### Observability

`src/observability/` writes JSON Lines traces per day (`trace/persist.py`, `logs/traces/traces-YYYY-MM-DD.jsonl`), keeps the process logger layered and daily-rotated (`logger.py`), hosts the shared service layer under `dashboard/services/` used by both the API routes and dashboard pages, and runs the evaluation stack in `evaluation/` (custom metrics, RAGAS bridge, composite evaluator, and `assembly.py` as the single assembly point for Web UI and CLI).

## Storage

Four stores, all under `data/db/`:

| Store | Technology | Contents |
| --- | --- | --- |
| `data/db/chroma/` | Chroma | Dense vectors, chunk text, metadata |
| `data/db/bm25/` | JSON index | Inverted index for sparse retrieval |
| `data/db/image_index.db` | SQLite | Extracted images and captions |
| `data/db/ingestion_history.db` | SQLite | Per-file ingestion history (`ingestion_history_v2`) for SHA256 dedup and collection scoping |

## Process boundaries

The three sidecars are deliberately isolated: separate virtualenvs, separate processes, loopback-only sockets, Bearer-token auth. The main venv never imports `sirchmunk`, `paddleocr`, or the PageIndex client library; it calls `POST /api/v1/search`-style HTTP endpoints through HTTP backends in `src/libs/`. Heavy model dependencies (torch for the cross-encoder, ragas for evaluation) are optional dependency groups (`[rerank]`, `[eval]`) that the main venv installs only on demand, with graceful runtime fallbacks when absent. The rationale for each boundary is recorded in [Background](background).

## Language and dependency profile

The backend is Python (>= 3.10, ~26k lines in `src/` plus ~19k in `scripts/`), with FastAPI, Chroma, PyPDF, and httpx as the core runtime dependencies in `pyproject.toml`. The frontend is TypeScript on Next.js (App Router, static export, ~7k lines in `frontend/` excluding build output). Full dependency inventory lives in [reference/dependencies](reference--dependencies).
