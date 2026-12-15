# Design decisions

The reasoning behind Switchyard's most opinionated choices, drawn from the frozen specs that recorded them.

Active contributors: chanity256

## Purpose

Each decision here was contested and then written down. This page condenses the whys so you don't re-litigate them — and links the specs where the full evidence lives.

## Sidecar process isolation

The red line — the main venv never `import sirchmunk` (nor `paddleocr`, nor PageIndex libraries) — comes from `docs/frozen/03_SIRCHMUNK_INTEGRATION_SPEC_frozen.md` §4, which verified each reason against sirchmunk source at a pinned commit:

- **Dependency conflicts and weight.** sirchmunk's core deps include torch (via sentence-transformers), a pre-release `kreuzberg`, duckdb, igraph/leidenalg — none of which the main project should carry.
- **Constructor side effects.** `AgenticSearch.__init__` can install `rga` from GitHub at import time, download models in background threads, read ~15 environment variables *at import time*, and register atexit hooks — behavior you cannot tolerate inside a test suite or MCP server process.
- **stdout pollution.** The upstream code unconditionally `print(..., flush=True)` on the DEEP path; its own MCP wrapper only redirects stdout during import. Since our MCP server's stdout is JSON-RPC only, an in-process integration would corrupt the protocol. Isolating the sidecar plus e2e line-by-line stdout assertions solves it.
- **Event-loop binding.** Upstream modules bind `AsyncOpenAI` pools and semaphores to the first asyncio loop they see, so a second `asyncio.run` fails; the HTTP sidecar boundary sidesteps the whole problem.
- **Crash containment.** A sidecar crash or hung LLM call cannot take down the API/MCP process; timeouts are independently controlled via our httpx client.

The same pattern was reused for the pageindex (`:8585`) and ocr (`:8586`) sidecars.

## Default-off for every optional capability

Agentic search, the mode router, tree search, and OCR all default to `enabled: false` in `config/settings.yaml`. The posture has a benchmark-driven core: the SB series found that **bare `rg` was strictly better than the sidecar** on a self-referential corpus (the G0 baseline, `scripts/sirchmunk/rg_baseline.py`), so the sidecar is an opt-in tool for corpora where its multi-hop LLM exploration actually pays, not a default path. Default-off also means zero loading, zero extra surface, and (for agentic) zero outbound LLM traffic unless the user turns it on. Evidence per capability: `features/benchmarks.md`.

## Optional dependency groups instead of heavy core deps

`pyproject.toml` keeps torch-bearing and eval-stack dependencies in extras (`rerank`, `eval`, `ingest-formats`, OCR/pageindex/sirchmunk venvs) rather than the core install. The main venv stays light, installs stay fast, and CI runs fully offline. This is the dependency-side twin of the sidecar decision: heavy capability lives at arm's length.

## Spec-driven development

Development runs on frozen specs in `docs/frozen/`: a backlog proposal graduates to `docs/specs/`, gets a task table and acceptance checklist, and freezes as a contract once closed. Frozen files are read-only — later findings append as errata, never rewrite history. The discipline is mechanically enforced by the read-guard hook (`.factory/hooks/read_guard.py`), which rejects edits to `src/` / `scripts/` / `tests/` unless the relevant spec was Read first in the session. Drift-guard tests lock structural invariants (dual extension registration, skill mirrors, docs links + MOC).

## Evaluation before tuning

Performance-affecting changes are gated by golden sets bound to index versions (the GS series), and benchmark suites (SB/SBF/LB/RCB) use pre-registered statistical procedures — paired bootstrap tests, fixed question sets with leak-exclusion patterns — rather than ad-hoc before/after numbers. The G0 rg-baseline finding above is the policy working as intended: the measurement said "don't turn this on by default," and the default stayed off.

## The agentic third route defaults to `tool_only`

Hybrid search can add agentic retrieval as a third route after dense + BM25 + RRF. The trigger policy defaults to `tool_only`: the agentic path is only taken when the caller explicitly asks, not automatically inferred. Given the latency cost (sidecar FAST mode spends two LLM calls per query), the token cost, and the untrusted-answer caveat, automatic triggering was judged not worth it; the auto mode router (MR series) exists to pick among *retrieval modes*, and even it treats the sidecar as a separately-gated capability.

## Related pages

- How the sidecar boundary is implemented: `../overview/architecture.md`
- Benchmark evidence: `../features/benchmarks.md`
- Security consequences of these choices: `../security.md`
