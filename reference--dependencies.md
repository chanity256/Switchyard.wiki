# Dependencies

Active contributors: chanity256

## Purpose

What needs to be installed, why some things are optional, and what the runtime expects at the system level. Install steps live in `overview/getting-started.md`; sidecar venvs in `applications/sidecars.md`.

## Python runtime dependencies (`pyproject.toml`, `requires-python >= 3.10`)

| Package | Version | Why |
|---|---|---|
| `pyyaml` | >= 6.0 | `config/settings.yaml` parsing (`src/core/settings.py`) |
| `langchain-text-splitters` | >= 0.3.0 | Recursive splitter backend |
| `chromadb` | >= 0.5.0 | Dense vector store (`src/libs/vector_store/chroma_store.py`) |
| `pypdf` | >= 4.0 | PDF loader (`src/libs/loader/`) |
| `fastapi` | >= 0.115, < 1.0 | Web API layer (`src/api/`) |
| `uvicorn` | >= 0.30 | API server process (`scripts/start_api.py`) |
| `python-multipart` | >= 0.0.9 | File uploads to the Web UI |
| `httpx` | >= 0.27 | SSE chat streaming and all sidecar HTTP backends |

## Optional extras

| Group | Pulls in | Why optional |
|---|---|---|
| `dev` | `pytest`, `pytest-check`, `pytest-socket` (CI runs network-disabled: `--disable-socket` + loopback allow-list), `httpx` | Test-only; pinned by CI (`pip install -e ".[dev,ingest-formats]"`) |
| `ingest-formats` | `markitdown[docx,pptx,xlsx]` | DOCX/PPTX/XLSX/HTML ingestion via MarkitdownLoader; not everyone ingests those formats |
| `rerank` | `sentence-transformers` (drags in torch, ~2 GB CPU disk) | Local Cross-Encoder reranking. Kept out of CI because socket-disabled CI cannot install torch. Without it, the `cross_encoder` backend raises on first rerank and falls back to fused ranking (D6 fallback channel 1) — behavior equals "not installed" |
| `eval` | `ragas==0.4.4` (pins exact version; transitively ~40 packages incl. datasets/langchain, upgrades langchain-core to 1.9+) | RAGAS evaluation only. Not in CI; without it the ragas backend is blocked by an availability pre-check and `RagasEvaluator` degrades on lazy import |

`requirements.txt` mirrors the runtime list plus the three dev test packages; it is the flat fallback — the authoritative resolution is the pyproject extras.

## Frontend (`frontend/package.json`, Node >= 20.9, repo standard is Node 22)

| Layer | Packages |
|---|---|
| Runtime | `next` ^16.4, `react`/`react-dom` ^19.3, `react-markdown` ^10.1 with `remark-gfm`, `remark-math`, `rehype-katex` + `katex` (math rendering), `mermaid` ^12.2 (diagrams), `lucide-react` (icons) |
| Styling | `tailwindcss` ^3.4, `postcss`, `autoprefixer` |
| Quality | `typescript` ^5.9, `eslint` ^9 + `eslint-config-next`, `vitest` ^5 + `@testing-library/react`/`dom` + `jsdom`, `@playwright/test` ^1.64 (e2e, opt-in, offline fake backend) |

## System prerequisites

| Requirement | Used by |
|---|---|
| Python >= 3.10 | Main venv (`.venv`) |
| Node 22 | Frontend build (`npm ci && npm run build` in `frontend/`) |
| ripgrep / ripgrep-all | Sirchmunk agentic search sidecar file scanning |
| pandoc + Chrome/Chromium | PageIndex sidecar document conversion before tree building |
| Model weights in sidecar venvs | OCR sidecar (PaddleOCR PP-OCRv5 mobile), reranker (downloads `BAAI/bge-reranker-v2-m3` on first use into the main venv) |

Sidecar venvs are separate (`.venv-sirchmunk`, pageindex setup script, `.venv-ocr`) precisely so their heavy dependencies never enter the main venv — see `applications/sidecars.md`.

## Internal runtime data (created at runtime, not installed)

| Path | Content |
|---|---|
| `data/db/chroma/` | Chroma persistent store |
| BM25 JSON index file | Sparse index (see `data-models.md` for the shape) |
| `data/db/image_index.db` | Image SQLite index; files under `data/images/` |
| `data/db/ingestion_history.db` | Ingestion history (SHA256 dedup) |
| `data/db/chat_sessions.db` | Chat session/message store |
| `data/db/tasks.db` | Background task state (ingestion/evaluation) |
| `logs/traces/`, `logs/app/` | Daily JSONL traces and app logs, 30-day retention by default |

All relative data paths anchor to the project root (`RAG_PROJECT_ROOT`), so the same layout appears wherever you start the process — see `configuration.md`.
