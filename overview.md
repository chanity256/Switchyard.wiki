# Switchyard overview

Switchyard (调车场, "shunting yard") is a pluggable, observable, local-first RAG (retrieval-augmented generation) service framework. It runs an ingestion pipeline, a hybrid retrieval engine (dense + BM25 + RRF fusion + rerank), and exposes the result through two front doors: a stdio MCP server for AI assistants like Copilot and Claude Desktop, and a FastAPI + Next.js Web UI for humans. The same project also serves as a working example of spec-driven, AI-assisted development: every feature series lives in a frozen spec under `docs/frozen/`, and project hooks enforce reading those specs before editing code.

## Who uses it

- **MCP client users** connect Copilot or Claude Desktop to the knowledge base through `src/mcp_server/` (see [MCP server](applications--mcp-server)).
- **Web UI users** chat with their documents and manage ingestion, traces, and evaluation in a browser at `127.0.0.1:8600` (see [Web UI](applications--web-ui)).
- **CLI users** run `scripts/ingest.py`, `scripts/query.py`, and `scripts/evaluate.py` directly (see [CLI](applications--cli)).
- **Contributors** work through frozen specs and a strict offline test discipline (see [How to contribute](how-to-contribute)).

## What it does

The core loop: documents go in through the ingestion pipeline (`src/ingestion/pipeline.py`), which loads (PDF, Markdown/Obsidian, DOCX/PPTX/XLSX/HTML), chunks, optionally enriches (LLM chunk refining, metadata, image captioning), embeds, and upserts into four stores: Chroma, a BM25 JSON index, an image SQLite index, and an ingestion-history SQLite. Queries hit the hybrid search engine (`src/core/query_engine/hybrid_search.py`), which fuses dense and sparse retrieval with RRF and optionally reranks with a local cross-encoder. Answers are generated with citations by the chat engine (`src/core/chat/engine.py`) or returned as ranked chunks by the MCP tools.

Everything is traced. Each ingestion and query writes stage-by-stage JSON Lines records to `logs/traces/`, and the Web UI renders them as waterfalls in the Ingestion Traces and Query Traces pages.

## Optional sidecars

Three retrieval aids run as separate processes in separate virtualenvs, each bound to loopback with Bearer auth:

| Sidecar | Port | Purpose | Default |
| --- | --- | --- | --- |
| sirchmunk | 8584 | Agentic search (rg/rga lexical recall + LLM iteration) | off |
| PageIndex | 8585 | Long-document tree retrieval with section/page citations | off |
| PaddleOCR | 8586 | Per-page OCR fallback for scanned PDFs | off |

The main virtualenv never imports sidecar libraries; it talks to them over HTTP only. This is a hard project red line, documented in [Background](background).

## Quick links

- [Architecture](overview--architecture) — system diagram and data flows
- [Getting started](overview--getting-started) — install, configure, run
- [Glossary](overview--glossary) — project vocabulary
- [By the numbers](by-the-numbers) — codebase statistics
- [Systems](systems) — ingestion, query engine, pluggable layer, observability
- [Features](features) — chat modes, agentic search, evaluation, benchmarks
