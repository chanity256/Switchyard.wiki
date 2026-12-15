# Debugging

Active contributors: chanity256

## Purpose

A runbook for the failures you will actually hit while running and developing Switchyard: where to look first, how to read a trace, and the cleanups that fix stuck environments.

## Health and service checks

Start by confirming what is actually up:

```bash
curl -s http://127.0.0.1:8600/health    # API/Web UI health (no auth required)
```

Sidecar status endpoints need their Bearer token: `Authorization: Bearer $SIRCHMUNK_API_TOKEN` against `:8584` `/api/v1/search/status`, and equivalents for pageindex (`:8585`) and ocr (`:8586`). Do not be alarmed by 401/500 lines in the startup log for sidecars — those are the manager's tokenless liveness probes and are expected, not faults.

## Where logs and traces live

- Application logs: `logs/`, with daily-rotated files per `docs/frozen/07_LOGGING_SPEC_frozen.md`.
- Trace events: JSON Lines at `logs/traces/traces-YYYY-MM-DD.jsonl`, one file per day, written by `TraceContext`.
- The Web UI is the easiest way in: the Query Traces and Ingestion Traces pages render each request as a stage waterfall, so you can see which pipeline stage (load, split, transform, embed, upsert — or retrieve, fuse, rerank) failed or was slow. Trace data comes from the observability layer; see [observability](systems--observability).
- Set `RAG_LOG_ROOT` to redirect all relative log paths — used by tests to isolate output.

## Common failures

From the README troubleshooting section:

- **API key errors** — check `api_key` in `config/settings.yaml` or the matching environment variable (`OPENAI_API_KEY` / `AZURE_OPENAI_API_KEY`). For Ollama, verify `base_url` (default `http://localhost:11434`) is reachable.
- **Dependency install failures** — confirm Python ≥ 3.10 and try upgrading pip first; on Windows, `chromadb` / `pillow` build issues are best avoided by using Python 3.11+.
- **Empty query results** — usually nothing has been ingested yet. Run `python scripts/ingest.py --path ... --collection default` first, then re-query. The Ingestion Traces page shows whether each ingestion stage succeeded.
- **MCP connection issues** — the client config must use an absolute `PYTHONPATH` (see README section 9). Verify the server starts manually with `PYTHONPATH=src python -m mcp_server.server`; its stdout must be pure JSON-RPC, so never route logs there.
- **Ragas not installed** — the `ragas` backend is an optional extra (`pip install -e ".[eval]"`). Without it or without credentials, selecting `ragas` fails fast before answer generation; `custom` metrics always work and `composite` skips the ragas member when `evaluation.ragas.enabled=false`.
- **Sidecar startup 401/500** — expected probe noise, as noted above.

## Cleanup: orphaned sidecar processes

If you closed a terminal instead of pressing Ctrl-C, sidecars survive as orphans and hold their ports. Kill everything at once:

```bash
lsof -ti :8600 -ti :8584 -ti :8585 -ti :8586 | xargs kill
```

Then relaunch normally with `python scripts/start_api.py --serve-ui --force --manage-sidecar`.

## Static checks for diagnosis

- `python scripts/check_redlines.py` — verifies the red lines statically: no `sirchmunk` imports in the main venv, no LLM fallback violations, MCP stdout discipline. Run it whenever you suspect an isolation rule was broken.
- `python scripts/measure_process.py --json` — reads git history offline to produce process-metric baselines (used by the SD5 maintenance loop; results live in `docs/analysis/process-metrics.md`).

## Key source files

| File | Role |
|---|---|
| `src/observability/` | TraceContext writers, logger, trace file helpers |
| `src/api/routes/traces.py` | Trace query API behind the Web UI pages |
| `scripts/sidecar_manager.py` | Sidecar lifecycle and health probes |
| `scripts/check_redlines.py` | Red-line static checks |

## Related pages

- [Observability](systems--observability) — trace data model and persistence
- [Testing](how-to-contribute--testing) — `RAG_LOG_ROOT` isolation in the test suite
- [Getting started](overview--getting-started) — normal startup commands
