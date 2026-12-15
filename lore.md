# Lore

The narrative history of Switchyard, reconstructed from the git history and the frozen specs in `docs/frozen/`. Every date below traces to a commit or a spec freeze; where the *why* is not recorded in commits, the text hedges rather than invents.

## Eras

### Prehistory (March 2026)
The first commits land on **2026-03-03**: "Modular RAG MCP Server — Complete implementation…" and a clean re-initialization the same day. On **2026-03-10**, a commit resets a `clean-start` branch to an empty skeleton — apparently a deliberate "start over from a lesson plan" snapshot. Then the history goes quiet for five months. Whether anything happened outside git during this window, the record does not say.

### Foundation rebuild (August 2026)
Development proper begins on **2026-08-12**, when Factory agent skills arrive and the staged build starts from scratch: directory tree (A1), pytest base (A2), settings with fail-fast validation (A3), then the entire Stage B pluggable layer in one day — Base* abstracts and factories for LLM, embedding, splitter, vector store, reranker, evaluator, with OpenAI/Azure/DeepSeek/Ollama backends (B1–B9). Stage C (data contracts, file integrity, loaders) and the retrieval/query engine (D1) follow on 2026-08-16 to 08-17, and the **MCP stdio server** (E1–E5: protocol handler, `query_knowledge_hub`, `list_collections`, `get_document_summary`) lands on **2026-08-17**. On **2026-08-18** a six-page **Streamlit dashboard** is built (G1–G6) alongside `DocumentManager` — the first Web UI, later retired.

### Consolidation and documentation (September–early October 2026)
A thin month (**4 commits in September**) sits between the foundation and the documentation push. On **2026-10-06** the repo reorganizes into `docs/` with an MOC index and freezes the ingestion-robustness spec (IR, re-frozen same day). The **sirchmunk agentic-search sidecar** appears on **2026-10-05** (S0 runbook scripts, golden question set, sidecar switched to DeepSeek) with its first gated run failing G0 — the tool stays disabled by default, a stance the project keeps. The SIRCHMUNK extension spec (SX) freezes **2026-10-14**.

### Web UI / Chat migration (mid-October 2026)
A `dashboard-api-migration` proposal is split from the roadmap on **2026-10-13**; the very next day the FastAPI backend materializes (WC0.2–WC9.4: pinned deps, auth, read/write routes, chat WebSocket, task events, static UI hosting), and the WebUI Chat spec freezes on **2026-10-15**. Logging discipline (LG) freezes **2026-10-17**. On **2026-10-18** frozen specs get their numbering scheme and the WebUI parity (WP) and sidecar (WS) specs are chartered and frozen — closing the Streamlit-to-Next.js transition. This is the densest documentation stretch of the project: 132 commits in October 2026.

### Sidecar and governance expansion (November 2026)
November is the busiest month (264 commits). CI workflows, network-disabled pytest and `check_redlines.py` arrive on **2026-11-13** under the AI-Native SDLC charter (SD); the same day the Streamlit retirement (SR0–SR5) executes and freezes as spec 10 — pages, entry point and the streamlit dependency are deleted, and the Next.js Web UI becomes the sole interface. A rapid spec cadence follows: CMC (chat mode colors, 11-14), ERD (evals read discipline, 11-15), KE (sirchmunk knowledge evolution, 11-15 — its paired experiment concludes "no gain"), MR (mode router, 11-19), RA (root anchoring, 11-20), EJR (17) and AC (collection isolation, 11-21). The **PageIndex tree-retrieval sidecar** is proposed 11-21, built 11-23 (PI1–PI3), wired into Chat 11-24, and frozen as spec 19 on **2026-11-25**; the **OCR sidecar** (PaddleOCR in an isolated venv, redline: main venv never imports paddle) follows on **2026-11-28** and freezes as spec 21 on **2026-11-29**. Multi-sidecar management (MS) freezes **2026-11-30**.

### Benchmarking and rename (December 2026)
The reranker gets multilingual support (RMU, frozen **2026-12-03**), then a benchmark wave: SB (sirchmunk vs hybrid) frozen **2026-12-06**, SBF **2026-12-06**, LB (longdoc) **2026-12-07**, RCB (real-corpus) **2026-12-09**. Trace perf (TP) and golden-set refresh (GS) freeze **2026-12-09**, RAGAS evaluation (EV) **2026-12-10**. On **2026-12-01** the project renames itself: the RN series (RN1–RN7) rebrands backend metadata, frontend, MCP serverInfo, logger names and finally the repo to **switchyard**, freezing as spec 23. A local workspace rename (WR) is proposed 12-01, executed and recorded **2026-12-15**. The SPE spec (upstream PR submission) freezes **2026-12-13**, and the last backlog proposal (markdown-remote-image) lands **2026-12-15** — where the record ends.

## Longest-standing features

By commit count (a rough proxy for surviving refactors):

- **`src/core/settings.py` — 29 commits**, the most-touched source file in the project. It was born on day one of the rebuild (A3, 2026-08-12) and has absorbed every new subsystem since: agentic search config (10-05), API/chat sections (10-14), OCR settings (11-28), mode router, tree search. It is the connective tissue of the codebase.
- **`src/libs/agentic_search/` — 15 commits** since 2026-10-05, evolving from a disabled experiment into a collection-isolated, upload-root-aware third retrieval route.
- **`frontend/` — 17 commits** since the WC migration (2026-10-14), grown from a parity port into seven admin pages plus Chat.
- **`src/ingestion/pipeline.py` — 12 commits**, anchored by the dual-registration drift guard that locks its extension list to `scripts/ingest.py`.

By contrast, `docs/frozen/01_DEV_SPEC_frozen.md` shows only 1 commit — apparently because it was born already "frozen," with history living in its predecessors.

## Deprecated features

- **Streamlit dashboard** — built 2026-08-18 as the first UI, retired **2026-11-13** (SR0–SR5): pages and entry deleted, `streamlit` removed from dependencies, `DashboardConfig` stripped from settings, docs and skill mirrors scrubbed of AppTest guidance. Replaced by the FastAPI + Next.js Web UI migrated in the WC series (2026-10-14 to 10-15).
- **Streamlit-only test guidance** — sidecar/dashboard unit tests were migrated to the offline fake-injection style during SR.
- **KE evolution experiments** — the knowledge-evolution paired runs (2026-11-15) concluded with a "no gain" verdict; the machinery remains but the spec records a negative result rather than an adopted feature.
- Git history also shows a `clean-start` branch stripped to a skeleton (2026-03-10) and the `auto-coder` skill renamed to `auto-builder` (2026-11-27) — renames rather than removals, but both mark abandoned names.

## Major rewrites

1. **March-to-August rebuild** — after the 2026-03-03 initial implementation and the 2026-03-10 clean-start reset, the August 2026 work (A–E stages) rebuilt the whole system in staged, spec-driven increments rather than resurrecting the March code.
2. **Dashboard-to-API migration** — proposed 2026-10-13, executed 2026-10-14: a Streamlit app talking to Python directly became a FastAPI service layer (`src/api/` routes over `src/observability/dashboard/services/`) with a static Next.js frontend. Streamlit was fully excised a month later (SR, 2026-11-13).
3. **Switchyard rename** — RN series, 2026-12-01: branding, metadata, logger scheme, MCP serverInfo and repo name all changed in one frozen, seven-task sweep.

## Growth trajectory

Commits per month: **2026-03**: 3 · **2026-08**: 75 · **2026-09**: 4 · **2026-10**: 132 · **2026-11**: 264 · **2026-12** (through 12-15): 139. The shape is two quiet months bracketing an accelerating ramp; 617 commits total.

Directory timeline: MCP server files first appear **2026-08-17**; `src/api/` **2026-10-14**; sidecar scripts stagger in — `scripts/sirchmunk/` **2026-10-05**, `scripts/pageindex/` **2026-11-21 to 11-23**, `scripts/ocr/` **2026-11-28** — with `sidecar_manager.py` freezing into spec 22 on **2026-11-30**. The `docs/` reorganization (2026-10-06) marks the point where documentation became a first-class, hook-guarded citizen; 30+ frozen specs followed in ten weeks, ending with SPE on **2026-12-13**.
