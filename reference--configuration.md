# Configuration reference

Active contributors: chanity256

## Purpose

All runtime configuration lives in `config/settings.yaml` and is parsed into dataclasses by `src/core/settings.py` (about 1,570 lines). Every pluggable component is assembled from these values by the factories described in `systems/pluggable-libs.md`; changing a backend means changing this file, not code.

## Loading and validation

- `load_settings()` in `src/core/settings.py` reads YAML, builds each section, then calls `validate_settings()`. Missing or invalid values raise `ConfigError` at startup (fail-fast); the message contains the field path, e.g. `embedding.provider`.
- Sections `llm`, `embedding`, `vision_llm`, `vector_store`, `retrieval`, `rerank`, `evaluation` are required. `splitter`, `observability`, `ingestion` (and all its subsections), `agentic_search`, `chat`, `mode_router`, `tree_search`, `api` are optional and fall back to defaults when missing entirely.
- Any string value of the form `${VAR}` is resolved from the environment by `_resolve_env`. If the variable is unset the placeholder text is kept as-is; sections that need the value (`agentic_search`/`tree_search`/`ocr` tokens when enabled, `mode_router.account_id`/`api_token` when enabled) treat an unresolved placeholder as missing and fail fast. API tokens never live in the file — see `../security.md`.
- Relative paths are anchored to the project root: `load_settings(path=None)` resolves the default file as `<project root>/config/settings.yaml` via `core.project_root.resolve_project_root()`. The root is `RAG_PROJECT_ROOT` if set, else `Path(__file__).parents[2]`. Explicitly passed relative paths still resolve against the CWD (CLI semantics).
- Cross-section checks: `chat.default_retrieval: auto` requires `mode_router.enabled`; `fallback_retrieval` of `agentic_fast`/`agentic_deep` requires `agentic_search.enabled` (and `allow_deep` for `agentic_deep`); `chat.default_retrieval: longdoc` requires `tree_search.enabled`.

## Core sections

| Section | Key fields (default) | Consumed by |
|---|---|---|
| `llm` | `provider`, `model` (required); `api_key`, `base_url`, `temperature` (0.0), `max_tokens`, provider extras (`azure_endpoint`, `deployment_name`); `extra` dict | `libs/llm` factory; AnswerGenerator, chat, chunk refiner, metadata enricher, mode router separately |
| `embedding` | `provider`, `model` (required); `dimensions`, `api_key`, `base_url`, `api_version`, `extra_headers` in `extra` | `libs/embedding` factory; dense encoder (ingest + query must share one model or the index must be rebuilt) |
| `vision_llm` | `provider`, `model` (required); `base_url`, `api_key`, `max_image_size` (2048) | `libs/llm` vision path; image captioner transform |
| `vector_store` | `backend` (required; `chroma`); `persist_path` (`./data/db/chroma`), `collection` | `libs/vector_store` factory (`chroma_store.py`, see data-models) |
| `splitter` | `provider` (`recursive`); `chunk_size` (1000), `chunk_overlap` (200), `separators` | `libs/splitter` factory; DocumentChunker |
| `retrieval` | `sparse_backend` (required; `bm25`), `fusion_algorithm` (required; `rrf`); `top_k_dense` (20), `top_k_sparse` (20), `top_k_final` (10), `rrf_k` (60) | `core/query_engine` — retrievers and RRF fusion |
| `rerank` | `backend` (required; `none` \| `cross_encoder` \| `llm`); `model` (`BAAI/bge-reranker-v2-m3`), `top_m` (30, repo config uses 10) | `libs/reranker` factory; query engine stage 4 |
| `evaluation` | `backends` (required list, e.g. `[ragas, custom]`); `golden_test_set` (`./tests/fixtures/golden_test_set.json`); `ragas.enabled` (false) | `observability/evaluation/assembly.py` (single assembly source for Web UI and CLI) |
| `observability` | `enabled` (true); `log_file` (`./logs/traces` — a directory means daily `traces-YYYY-MM-DD.jsonl`, a `.jsonl` suffix means one file); `app_log_dir` (`./logs/app`); `retention_days` (30, 0 = keep all); `log_level` (INFO); `detail_level` (standard) | `core/trace/persist.py`, `observability/logger.py` |

Note on `rerank`: unknown top-level keys under `rerank:` are collected into `RerankConfig.extra` — so `max_length`, `device`, `batch_size` sit directly under `rerank:`, **not** under a nested `extra:` sub-dictionary. `max_length` (e.g. 1024) is passed to the Cross-Encoder; invalid values fall back to the model default with a warning.

## Ingestion (`ingestion`, all subsections optional)

| Subsection | Key fields (default) | Consumed by |
|---|---|---|
| `chunk_refiner` | `use_llm` (false — rules only), `prompt_path` (`config/prompts/chunk_refinement.txt`); LLM failures degrade to rules | transform stage |
| `metadata_enricher` | `use_llm` (false), title/summary/tags fallback rules | transform stage |
| `image_captioner` | `enabled` (false), `prompt_path`; failures keep `image_refs` and flag unprocessed images | image captioner + vision LLM |
| `batch_size` | 32 | BatchProcessor (one provider call per batch) |
| `retry` | `max_attempts` (1 = off), `initial_backoff_s` (2.0), `backoff_multiplier` (2.0, must be > 1), `backoff_jitter` (0.2, in [0,1)) | pipeline retry for retryable errors only |
| `version_policy` | `parser_version`/`chunk_version`/`embedding_version` = `auto` (derived from loader class / splitter params / embedding model), `on_embedding_mismatch` (`stale` = warn+skip \| `rebuild` = prompt full rebuild; never auto-rebuilds) | ingestion history records |
| `source_filters` | `include_patterns` (empty = accept all), `exclude_patterns` (default `[".obsidian/**", ".trash/**", "templates/**"]`); exclude wins over include, filters run before extension checks | directory scan |
| `ocr` | `enabled` (false), `backend` (`paddleocr_http`), `base_url` (`http://127.0.0.1:8586`), `api_token` (`${OCR_API_TOKEN}`, required when enabled), `timeout_s` (180), `min_page_chars` (20), `skip_blank_pages` (true), `on_error` (`fallback` \| `fail`), `max_pages_per_request` (10), `dpi` (200, 72–600), `lang` (`ch`) | `src/libs/ocr/` HTTP client → OCR sidecar; the main venv never imports paddleocr |

## Runtime feature sections

| Section | Key fields (default) | Notes |
|---|---|---|
| `agentic_search` | `enabled` (false), `backend` (`sirchmunk_http`), `base_url` (`http://127.0.0.1:8584`), `api_token` (`${SIRCHMUNK_API_TOKEN}`), `mode` (`FAST` \| `DEEP`), `allow_deep` (false), `timeout_s` (30), `top_k_files` (5), `max_loops` (6), `max_token_budget` (32000), `max_depth` (null), `enable_dir_scan` (true), `trigger` (`tool_only` \| `fallback` \| `always`), `trigger_score_threshold` (0.5, uncalibrated placeholder), `trigger_min_results` (1), `allowed_roots` (must be non-empty when enabled), `denied_substrings` (default `[".env", ".git", "data/db"]`) | PathGuard allow-list doubles as the evidence boundary; enabling sends file contents to the sidecar's LLM. See `applications/sidecars.md` |
| `chat` | `enabled` (true), `history_max_turns` (10), `history_max_tokens` (32000), `relevance_filter` (true), `query_rewrite` (true), `default_retrieval` (`hybrid`), `max_context_chunks` (8), `session_db` (`./data/db/chat_sessions.db`), `max_connections` (100), `pipeline_max_retries` (1), `fallback_to_chat_only` (false), `agentic_progress_stream` (false — sync search by default due to SX5.3 upstream thread leak) | `core/chat/` |
| `mode_router` | `enabled` (false), `backend` (`cloudflare_workers_ai`), `model` (`clef-flash`), `account_id` (`${CLOUDFLARE_ACCOUNT_ID}`), `base_url` (null), `api_token` (`${MODE_ROUTER_API_TOKEN}`), `timeout_s` (3 — decision happens before every retrieval, timeout falls back), `min_confidence` (null = disabled), `fallback_retrieval` (`hybrid`) | `libs/mode_router`; the decision model is HTTP-only (red line: no inference deps in the main venv) |
| `tree_search` | `enabled` (false), `backend` (`pageindex_http`), `base_url` (`http://127.0.0.1:8585`), `api_token` (`${PAGEINDEX_API_TOKEN}`), `timeout_s` (240), `index_timeout_s` (1800 for `pageindex_sync`), `max_nodes` (5), `max_loops` (3), `max_token_budget` (32000), `allowed_roots`, `denied_substrings` (same defaults as agentic) | `libs/tree_search` → PageIndex sidecar |
| `api` | `enabled` (false — only gates `scripts/start_api.py`, use `--force` to override), `host` (`127.0.0.1`), `port` (8600), `api_token` (`${RAG_API_TOKEN}`; unresolved = no token, and a non-loopback host then fails to start), `allowed_origins` (`["http://localhost:3000"]`), `serve_ui` (false), `static_dir` (`./frontend/out`), `tasks_db` (`./data/db/tasks.db`), `max_upload_mb` (100), `deep_progress_stream` (false) | `src/api/`; token checked by `api/security.py`, see `../security.md` |
