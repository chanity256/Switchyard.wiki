# Features

Retrieval feature tracks beyond the default hybrid (dense + BM25 + RRF) path, plus the evaluation and benchmark machinery that decides which of them ship enabled.

Active contributors: chanity256

## Chat modes

How the Chat interface exposes retrieval modes (auto routing via the mode router, explicit longdoc/agentic selection, per-mode coloring and capabilities). See [chat-modes/index.md](chat-modes/index.md).

## Agentic search

Indexless file search via the Sirchmunk sidecar: grep-based lexical recall with LLM-driven multi-hop exploration, guarded by a two-layer PathGuard and scoped per collection. Default off; used by the `agentic_search` MCP tool and as an optional third route in hybrid search. See [agentic-search.md](features--agentic-search).

## Longdoc tree search

PageIndex tree retrieval for long documents: a sidecar builds a section tree per document and walks it at query time, returning section/page/line-level citations. Tens of seconds per query, so it is opt-in only. See [longdoc-tree-search.md](features--longdoc-tree-search).

## OCR fallback

Scanned-PDF rescue during ingestion: pages whose extracted text layer is empty are re-rasterized and recognized by a PaddleOCR sidecar, per page, without touching text-layer pages. Default off. See [ocr-fallback.md](features--ocr-fallback).

## Evaluation

Custom and RAGAS evaluation of retrieval and answer quality, golden test sets bound to index versions, and a single assembly source shared by Web UI and CLI. See [Evaluation](features--evaluation).

## Benchmarks

Gate-script benchmark suites (Sirchmunk vs hybrid, LongDoc vs hybrid, real-corpus and freshness suites) that produce the evidence behind default-on/off decisions. See [Benchmarks](features--benchmarks).
