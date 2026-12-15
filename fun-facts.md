# Fun facts

## The name comes from a railway yard

Before December 2026, the project had no name at all — it was literally called "Modular RAG MCP Server" (`modular-rag-mcp-server` on PyPI, GitHub slug `chanity256/MODULAR-RAG-MCP-SERVER`). The rename spec (`docs/frozen/23_SWITCHYARD_RENAME_SPEC_frozen.md`, RN series) admits the old name "only describes the tech stack" and chose **Switchyard (调车场)** because it captures the two most recognizable behaviors: the auto router *shunting* queries between retrieval modes, and sidecars coupling/uncoupling like rail cars. Seven RN tasks renamed the package, CLI entry (`switchyard-mcp-server`), frontend, logger names across 28 files, and the fork — while frozen specs and archived test corpora were deliberately left with the old name, as a historical record.

## Zero TODOs (and that's not an accident)

`grep -rn "TODO\|FIXME\|HACK" src/ scripts/ --include="*.py"` returns **0 matches**. In a ~26k-LOC Python codebase this is unusual, and it's enforced by culture rather than luck: anything that needs doing gets a task row in one of the 36 frozen specs in `docs/frozen/`, so nothing is left rotting in comments.

## The config file became the biggest file in the project

`src/core/settings.py` is **1,573 lines** — the single largest Python file (`pipeline.py` is a distant second at 878). It's a pure dataclass config model plus fail-fast validation, no business logic, yet it's also one of the churniest: 29 commits since birth, touched 20 times in the last 90 days. Every new pluggable backend, sidecar, or benchmark suite adds a section — the config surface is a fossil record of the project's growth.

## Three files survived a full wipe

The oldest commits are dated **2026-03-03**, but there's a twist: a 2026-03-10 commit on `clean-start` (`b56c5f2 chore: reset clean-start branch - remove all code...`) deleted everything. The surviving `settings.py`, `types.py`, and `ingestion/pipeline.py` all trace back to that first day via the dev branch history — and `pipeline.py` is still actively evolving (12 commits since March, most recently 2026-12-05), now with SHA256 incremental ingestion and a drift-guard test locking its extension registry to `scripts/ingest.py`.

## Documentation outweighs the source code

`docs/` contains **~155,000 words** of markdown versus **~82,000 words** in all of `src/` — nearly 2:1. The docs/ tree holds 36 frozen specs (RN, IR, WC, LG, KE, MR, RA, PI, CER, OCR, MS, RMU, and more), each with task tables and acceptance checklists, all produced within about nine months. Backing this up: **197 test files / 3,117 test functions** against 174 source `.py` files — tests alone outweigh the implementation more than 18:1 by file count.

*All figures gathered 2026-12-15 from `git log`, `grep`, and `wc` on this repository.*
