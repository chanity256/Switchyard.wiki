# Migration context

The major transitions that shaped the current codebase: two UI migrations, two renames, and a storage schema evolution.

Active contributors: chanity256

## Purpose

Explain why certain things are where they are — why there is a `dashboard/services/` layer with no dashboard, why `settings.yaml` has no `dashboard:` section, why some docs still say an old name — and point to the specs that recorded each move.

## Streamlit → Web UI retirement (SR series)

`docs/frozen/10_STREAMLIT_RETIREMENT_SPEC_frozen.md`: once the Next.js Web UI became the primary interface (WC0–WC10 frozen), the Streamlit dual track was retired (2026). SR0–SR2 deleted the page layer (`src/observability/dashboard/app.py`, `pages/`, `scripts/start_dashboard.py`) and removed the `streamlit>=1.36` dependency; SR3 dropped `DashboardConfig` and the `dashboard:` config section (with an old-config compatibility test); SR4–SR5 synced docs and skills. The **services layer was deliberately kept** — `src/observability/dashboard/services/` remains the shared service tier for `src/api/`, which is why the directory name outlives the dashboard.

## Dashboard pages → API service-layer migration

`docs/frozen/dashboard-api-migration_backlog_frozen.md` recorded the earlier front/back split: the original Streamlit dashboard called pipeline internals directly, which couldn't serve a separate web frontend. The migration established the target architecture — FastAPI routes in `src/api/routes/` delegating to the shared services layer (`DataService`, `TraceService`, `ConfigService`, `SearchService`, `IngestionService`, `EvaluationService`, `QueryService`), with the rule that services never import Pipeline or core components directly. The SR retirement above was the final step of that arc.

## Project rename to Switchyard (RN series)

`docs/frozen/23_SWITCHYARD_RENAME_SPEC_frozen.md`: rebranded the project (originally `MODULAR-RAG-MCP-SERVER`) across `pyproject.toml`, FastAPI title, MCP `SERVER_NAME`, frontend brand/npm package, logger names (21 call sites), and the GitHub fork (`chanity256/Switchyard`, RN7, one PR). §2.2 defines the deliberate old-name whitelist: frozen-spec text and historical URLs are never rewritten (GitHub 301s cover them), experiment records (`*_results.json`, `evals/baseline.json` `source_run`) and test corpora keep old references because they are historical records or retrieved content, not identifiers. Python import paths never depended on the name, so no package dirs moved.

## Local workspace rename (WR series)

`docs/specs/LOCAL_WORKSPACE_RENAME_SPEC.md`: after RN renamed the *brand*, the local checkout directory still said `MODULAR-RAG-MCP-SERVER`. WR1 renamed the directory; WR2 rebuilt all four venvs in place (`.venv`, `.venv-sirchmunk`, `.venv-pageindex`, `.venv-ocr`) because venv shebangs and `pyvenv.cfg` bake in absolute paths and are not relocatable; WR3 fixed the SD4 automation prompts that embedded the old repo URL (an RN7 drift) and stale test baselines; WR4 verified. No business code changed — `resolve_project_root()` (RA series) derives paths from code location, so `data/` and `logs/` moved with the directory untouched.

## Storage evolution: `ingestion_history_v2`

Per `README.md` §3 and `docs/frozen/04_INGESTION_ROBUSTNESS_SPEC_frozen.md`: ingestion history lives in `data/db/ingestion_history.db`, table `ingestion_history_v2`. When opening a legacy database for the first time, the code migrates automatically and renames the old table to `ingestion_history_legacy_backup` instead of deleting it — SHA256-based incremental dedup runs on the new schema, with the old rows preserved for inspection.

## Key source files

| File | Role |
|---|---|
| `src/observability/dashboard/services/` | shared service layer (survived both UI migrations) |
| `src/api/routes/` | API routes consuming the services layer |
| `src/ingestion/storage/` | ingestion history schema and legacy migration |
| `src/core/project_root.py` | root anchoring that made the directory rename trivial |

## Related pages

- Current architecture: `../overview/architecture.md`
- Why the sidecars exist as separate processes: `design-decisions.md`
