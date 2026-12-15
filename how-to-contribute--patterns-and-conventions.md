# Patterns and conventions

The cross-cutting rules every module follows. The authoritative statement of architecture and contracts is `docs/frozen/01_DEV_SPEC_frozen.md`; this page summarizes what shows up in code review.

## Layered dependencies

`src/mcp_server/` and `src/api/` depend on `src/core/`; `src/core/` depends on `src/ingestion/` and `src/libs/`; nothing above imports a specific backend directly. The service layer in `src/observability/dashboard/services/` is shared by API routes and dashboard pages, and is forbidden from importing Pipeline or core components directly (it goes through services).

## Pluggable component shape

Every swappable component in `src/libs/` follows one shape: an abstract `Base*` class defining the contract, a factory function that reads `config/settings.yaml`, and one module per backend. Examples: `src/libs/reranker/base_reranker.py` + `reranker_factory.py` with `none`/`cross_encoder`/`llm` backends; `src/libs/tree_search/base_tree_search.py` with `http_backend.py` and a `fake_backend.py` used by offline tests. New backends add a module and a factory branch, never edit business code.

Optional capabilities (agentic search, mode router, tree search, OCR) default to `enabled: false` and degrade gracefully when their sidecar or optional dependency is absent. Heavy dependencies live in optional groups (`[rerank]`, `[eval]`, `[ingest-formats]`) so the core install stays small and CI stays offline; when an optional backend is missing at runtime, the code raises a clear error or falls back (e.g., cross-encoder rerank without torch returns fused ranking unchanged).

## Configuration

- `src/core/settings.py` is the single config model: dataclasses per section, loaded from `config/settings.yaml` by `load_settings()`.
- Missing config keys fall back to defaults; invalid values fail fast at startup.
- New settings go through validation and, when they change behavior, a spec note — config fields are part of module contracts.

## Red lines (statically checked)

`scripts/check_redlines.py` enforces:

1. No `sirchmunk` import in the main venv — sidecars are HTTP-only (`src/libs/agentic_search/http_backend.py` is the sole client). Same pattern for OCR (`paddleocr`/`pypdfium2`) and PageIndex.
2. MCP server stdout carries only JSON-RPC; logs go to stderr.
3. LLM fallback discipline in the libs layer.

## Test discipline

- Unit/integration tests are deterministic and offline. External dependencies are faked (`httpx.MockTransport` for HTTP clients, fake LLM/embedding backends in tests).
- Side-effectful invariants get drift-guard tests, e.g., dual registration of ingest extensions (`src/ingestion/pipeline.py` and `scripts/ingest.py`) is locked by a unit test, as is skill-mirror freshness.
- Real-model and real-sidecar tests are gated: `RAG_LLM_INTEGRATION`, `RAG_E2E_INTEGRATION`, `RAG_AGENTIC_INTEGRATION`. They never run by default.
- Log-related tests isolate output with `RAG_LOG_ROOT` (LG series).

## Docs discipline

- `docs/MOC.md` indexes every docs file; a hook checks links and registration on each turn.
- README's navigation table mirrors MOC entries.
- Frozen specs are immutable history: no new tasks in their tables; new work goes through `docs/backlog/`.

## Skills single source

Shared agent skills live only in `.factory/skills/`; `python scripts/sync_skills.py` (run after edits) mirrors them to `.claude/skills/` and `.github/skills/`. Hand-editing mirrors is caught by `test_skill_mirrors.py`.

## Naming

- Series codes prefix branches, specs, and task IDs (`feat/pi-tree-retrieval`, `PI0`, `IR3`).
- Python modules are snake_case; frontend files follow Next.js conventions with lowercase-hyphen page dirs under `frontend/app/`.
- Config sections in `settings.yaml` mirror the dataclass names in `src/core/settings.py`.
