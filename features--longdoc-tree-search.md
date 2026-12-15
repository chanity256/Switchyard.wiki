# Longdoc tree search

PageIndex tree retrieval for long documents: a sidecar builds a hierarchical section tree per document, and at query time walks the tree under LLM node selection to return evidence with section, page, or line-level citations. Opt-in only — it trades tens of seconds per query for navigation that chunk-based retrieval cannot do.

Active contributors: chanity256

## Purpose

Chunk-based hybrid retrieval fragments very long PDFs and Markdown documents; a tree lets the retriever descend from the document root to the right section and cite where inside the document the answer lives (page range for PDF, line range for Markdown). The red line mirrors the Sirchmunk one: the main venv never `import pageindex` — everything goes over HTTP to a sidecar on port 8585.

## Directory layout

- `src/libs/tree_search/` — pluggable backend package (contract, HTTP backend, converter, fake, factory).
- `scripts/pageindex/` — sidecar implementation and launcher (`start_sidecar.sh`), separate venv, port 8585.
- `scripts/pageindex_sync.py` — index reconciliation against ingestion history.
- `src/core/query_engine/hybrid_search.py` / chat longdoc path — where tree retrieval is invoked as a mode.

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| Contract | `src/libs/tree_search/base_tree_search.py` | `TreeSearchRequest`/`Response`, `TreeEvidence`, error hierarchy |
| HTTP backend | `src/libs/tree_search/http_backend.py` | POST sidecar `/api/v1/search`, error mapping, `elapsed_ms` |
| Converter | `src/libs/tree_search/converter.py` | `parse_search_data`: sidecar JSON → dataclasses |
| Fake backend | `src/libs/tree_search/fake_backend.py` | deterministic offline test double |
| Factory | `src/libs/tree_search/tree_search_factory.py` | key `pageindex_http` (sole production backend) |
| Sync runner | `scripts/pageindex_sync.py` | plan/execute reconciliation, pure functions, injectable clients |

## How it works

```mermaid
sequenceDiagram
    participant H as Chat retriever (longdoc mode)
    participant B as PageIndexHttpBackend
    participant S as pageindex sidecar :8585
    participant L as sidecar LLM
    H->>B: search(query, source_paths, budgets)
    B->>S: POST /api/v1/search (Bearer token)
    S->>L: walk tree, select nodes (iterative)
    S-->>B: evidences + llm_call_count + total_llm_tokens
    B-->>H: TreeSearchResponse
```

### Request and evidence contract

`TreeSearchRequest` carries the query, `source_paths` (absolute paths already through PathGuard; `None` = all indexed documents, an **empty list** is legal and returns zero evidence — fail-closed), and request-level overrides for `max_nodes`, `max_loops`, `max_token_budget`. Each `TreeEvidence` has `source_path`, `doc_id`, `node_id`, `text`, optional score, and a `section` path (root-to-node titles joined with `" > "`). Position fields are format-dependent: Markdown evidence fills `line_start`/`line_end` (1-based, closed interval, `page_*` None); PDF evidence fills `page_start`/`page_end` (`line_*` None). When repositioning fails, only `section` survives.

### Index synchronization

`scripts/pageindex_sync.py` aligns the sidecar's index with ingestion history v2 `success` records: hash changed → rebuild; gone from history → delete (full mode only; `--collection C` never deletes, to avoid clobbering other collections' trees); non-`.pdf`/`.md`/`.markdown` skipped and counted. Same-path records with conflicting `file_hash` resolve by recomputing SHA256 of the file on disk. Markdown conversion and tree building both happen inside the sidecar — the script sends only the path and hash; `render:` errors are reported separately from build failures. `--dry-run` prints the plan without writes.

### Costs and privacy

Per query: tens of seconds wall clock and roughly 8K LLM tokens (node selection is LLM-driven; the response reports `llm_call_count` and `total_llm_tokens`). Per document: tree building costs on the order of 200–330K tokens for typical long documents (the LB benchmark's full-build extrapolation reached ~26M tokens for a 10-K corpus, ~3.7 h). **Privacy note**: document text is sent to the sidecar's LLM for both tree building and query-time navigation — only use on content acceptable for that model endpoint. Default `tree_search.enabled` is `false`.

## Benchmark evidence

The LB suite (`scripts/benchmark_longdoc_vs_hybrid.py`, `docs/frozen/26_LONGDOC_HYBRID_BENCHMARK_SPEC_frozen.md`) compared tree retrieval against hybrid search end-to-end with a blind judge: hybrid significantly wins on traditional-RAG question classes, 10-K cross-section questions showed no significant difference, and LongDoc's citation faithfulness led across the board. The decision: hybrid stays the default, longdoc does not enter the mode router as an automatic choice (kept as an explicit user-selectable mode), and `evaluate.py` was left untouched.

## Integration points

- Chat and Playground expose longdoc as an explicit mode; see [chat-modes/index.md](chat-modes/index.md).
- Sidecar process, port, and `.env-pageindex`: [../applications/sidecars.md](applications--sidecars).
- PathGuard passes through from `src/libs/agentic_search/path_guard.py` (reused, not duplicated).

## Entry points for modification

- Backend or request changes: `src/libs/tree_search/`, driven by the `tree_search` section of `config/settings.yaml` (`src/core/settings.py::TreeSearchConfig`).
- Sync behavior: `scripts/pageindex_sync.py` (pure functions; `main` accepts injected settings/history/client factory for offline tests).
- Sidecar internals: `scripts/pageindex/`; read `docs/frozen/19_PAGEINDEX_TREE_RETRIEVAL_SPEC_frozen.md` first — the read-guard hook requires it.

## Key source files

| File | Purpose |
|---|---|
| `src/libs/tree_search/base_tree_search.py` | request/evidence/response contract |
| `src/libs/tree_search/http_backend.py` | HTTP transport with timeout/backend/response error typing |
| `src/libs/tree_search/converter.py` | sidecar JSON → typed response |
| `scripts/pageindex_sync.py` | index reconciliation (rebuild/delete/skip) |
| `scripts/pageindex/` | sidecar server and launcher (:8585) |
