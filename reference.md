# Reference

Active contributors: chanity256

This section is the lookup layer of the wiki: exact configuration fields and defaults, the core data contracts and storage schemas, and the dependency inventory. For how the config values drive backend assembly, see `systems/pluggable-libs.md`; for install steps see `overview/getting-started.md`.

## Pages

- **[Configuration reference](reference--configuration)** — Every section of `config/settings.yaml` as parsed by `src/core/settings.py`: key fields, defaults, which module consumes each, plus fail-fast validation, `${ENV}` placeholder resolution, and `RAG_PROJECT_ROOT` path anchoring. The largest page; use the table of contents-style tables to jump to a section.
- **[Data models](reference--data-models)** — The core contracts in `src/core/types.py` (Document, Chunk, ChunkRecord, ProcessedQuery, RetrievalResult, ImageRef) and the on-disk shapes of the four stores: Chroma, the BM25 JSON index, the image SQLite index, the ingestion history SQLite table, plus the trace JSONL record and the `src/api/schemas/` modules.
- **[Dependencies](reference--dependencies)** — Runtime and optional dependency groups from `pyproject.toml` and `requirements.txt`, the frontend stack from `frontend/package.json`, system prerequisites (Python, Node, ripgrep, pandoc, sidecar venvs), and the internal runtime data files under `data/db/`.

## Related pages

- `systems/pluggable-libs.md` — how factories consume these config sections.
- `overview/getting-started.md` — installation and first run.
- `applications/sidecars.md` — sidecar processes, ports, and their env files.
- `../security.md` — tokens (`RAG_API_TOKEN`, sidecar tokens) and trust boundaries.
