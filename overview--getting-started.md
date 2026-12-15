# Getting started

Prerequisites, install, configuration, and the commands to run each entry point. All commands run from the repository root. Python >= 3.10 (3.11+ recommended on Windows for chromadb/pillow), Node 22 for the frontend.

## Install

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
# Optional extras:
pip install -e ".[ingest-formats]"   # DOCX/PPTX/XLSX/HTML via markitdown
pip install -e ".[rerank]"           # local cross-encoder rerank (pulls torch, ~2 GB)
pip install -e ".[eval]"             # RAGAS evaluation backend (ragas==0.4.4)
```

Dev tooling: `pip install -e ".[dev]"` (pytest, pytest-socket, pytest-check).

## Configure

Copy `config/settings.yaml` and set at least the embedding provider:

```yaml
embedding:
  provider: openai          # openai / azure / ollama
  model: text-embedding-3-small
  api_key: ${OPENAI_API_KEY}   # env-var placeholders supported
```

`llm.*` is needed for answer generation, LLM-based transforms, LLM rerank, and RAGAS. `vision_llm.*` is needed for image captioning. Fully offline operation works with `embedding.provider: ollama`. Validation is fail-fast: invalid values abort at startup, missing keys fall back to defaults (`src/core/settings.py`).

## Ingest, query, evaluate (CLI)

```bash
python scripts/ingest.py --path data/documents/ --collection default   # first ingest
python scripts/ingest.py --path data/documents/ --collection default --sync --dry-run  # plan only
python scripts/query.py --query "how to configure Azure?" --verbose
python scripts/evaluate.py --evaluator custom --top-k 5                # offline metrics
```

Supported formats out of the box: `.pdf`, `.md` (Obsidian-aware). `.docx`/`.pptx`/`.xlsx`/`.html` need `[ingest-formats]`. Exit codes: 0 all ok, 1 some files failed, 2 usage/config error. Sync modes `--sync`/`--prune`/`--retry-failed` are mutually exclusive; `--force` cannot combine with them.

## Web UI (primary interface)

```bash
(cd frontend && npm ci && npm run build)          # produces frontend/out/
python scripts/start_api.py --serve-ui --force    # http://127.0.0.1:8600
```

`api.enabled` defaults to false; `--force` overrides for local runs, or set `api.enabled: true` in config. The home page is Chat; seven admin pages (Overview, Data Browser, Ingestion Manager, Ingestion Traces, Query Traces, Evaluation, Query Playground) cover management. Non-loopback access requires `RAG_API_TOKEN`.

## MCP server

```bash
PYTHONPATH=src python -m mcp_server.server
```

Copilot (`.vscode/mcp.json`) or Claude Desktop config points at the same module with `PYTHONPATH` set to the repo's `src/` absolute path. See the README's client examples or [MCP server](applications--mcp-server).

## Sidecars (all optional, default off)

Each sidecar has a setup script, an env template, and a launcher:

```bash
# sirchmunk (agentic search) — requires ripgrep + ripgrep-all
bash scripts/sirchmunk/setup_venv.sh
cp scripts/sirchmunk/env.example .env-sirchmunk    # fill LLM_API_KEY / SIRCHMUNK_API_TOKEN
bash scripts/sirchmunk/start_sidecar.sh            # 127.0.0.1:8584

# pageindex (longdoc tree retrieval) — requires pandoc + Chrome/Chromium
bash scripts/pageindex/setup_venv.sh
cp scripts/pageindex/env.example .env-pageindex
bash scripts/pageindex/start_sidecar.sh            # 127.0.0.1:8585

# ocr (scanned-PDF fallback)
bash scripts/ocr/setup_venv.sh
cp scripts/ocr/env.example .env-ocr
bash scripts/ocr/start_sidecar.sh                  # 127.0.0.1:8586
```

Then enable the matching section in `config/settings.yaml` (`agentic_search.enabled`, `tree_search.enabled`, `ingestion.ocr.enabled`). One command can start the API, the Web UI, and every enabled sidecar, with reverse-order cleanup on Ctrl-C:

```bash
for f in .env-sirchmunk .env-pageindex .env-ocr .env-mode-router.local; do set -a; . "./$f"; set +a; done
python scripts/start_api.py --serve-ui --force --manage-sidecar
```

## Tests

```bash
pytest tests -q                    # full offline suite (zero network, ~3800 tests)
pytest tests/unit/test_settings.py -q   # single file
pytest tests/e2e_web -q            # Web UI smoke (skips if frontend/out not built)
(cd frontend && npm run typecheck && npm run lint && npm test)
```

The CI-equivalent command adds socket isolation:

```bash
NO_PROXY='*' pytest tests -q --disable-socket --allow-unix-socket --allow-hosts=127.0.0.1,localhost,::1
python scripts/check_redlines.py   # static red-line checks
```

Real-model and real-sidecar smoke tests stay gated behind `RAG_LLM_INTEGRATION=1`, `RAG_E2E_INTEGRATION=1`, and `RAG_AGENTIC_INTEGRATION=1` and never run in the default suite. Test strategy details: [testing](how-to-contribute--testing).

## Troubleshooting quick hits

- **Query returns nothing**: ingest first (`scripts/ingest.py`), then check the Ingestion Traces page for per-stage failures.
- **MCP won't connect**: `PYTHONPATH` must be the absolute path to the repo's `src/`.
- **RAGAS selected but not installed**: it is an optional group; without it the evaluation pre-check fails fast before spending tokens.
- **Sidecar 401/500 in startup logs**: expected; the manager's liveness probes carry no token.
