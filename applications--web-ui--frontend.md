# Web UI frontend

Active contributors: chanity256

## Purpose

`frontend/` is a Next.js (App Router, React 19) application compiled to a static export and served by the FastAPI backend from disk. The Chat home page is the main product surface; the seven admin pages cover observability and data management. Frontend code derives from the sirchmunk `web/` frontend (Apache-2.0), adapted per `frontend/NOTICE`, with a project-owned API client and token handling.

## Directory layout

```
frontend/
├── app/                # App Router pages
│   ├── page.tsx        # Chat home (renders ChatView)
│   ├── overview/       # system overview cards and stats
│   ├── ingestion-manager/
│   ├── ingestion-traces/
│   ├── query-traces/
│   ├── data-browser/
│   ├── evaluation/
│   └── query-playground/
├── components/
│   ├── chat/           # ChatView, Composer, MessageBubble, SourcesPanel, ...
│   ├── dashboard/      # AsyncState, DataTable, MetricCard, Section, StageViews
│   ├── documents/      # DocumentDetailView, Pagination, ImageThumb, DeleteDocumentControl
│   ├── ingestion/      # IngestionForm, IngestionResultView, ManagedDocuments
│   ├── evaluation/     # EvaluationForm, EvalReportView, EvalHistory
│   ├── search/         # PlaygroundView, ResultView
│   ├── tasks/          # TaskStatusView, RecentTasks
│   ├── Sidebar.tsx     # nav shell, collapsible, theme toggle
│   └── ThemeScript.tsx # dark/light bootstrap
└── lib/                # api client and per-domain data helpers
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| API client | `frontend/lib/api.ts` | Base URL, token storage, `apiFetch`, `wsUrl` |
| Nav model | `frontend/lib/nav.ts` | `NAV_ITEMS` (8 entries) and active-path matching |
| Chat turn client | `frontend/lib/chat/client.ts` | One WebSocket per message, see [Chat](applications--web-ui--chat) |
| Search stream client | `frontend/lib/searchClient.ts` | Playground deep-progress WS (`/api/v1/search/ws`) |
| Task helpers | `frontend/lib/tasks.ts` | Task types, snapshots, WS recovery, see [Background tasks](applications--web-ui--background-tasks) |
| Trace shaping | `frontend/lib/traces.ts` + `frontend/lib/normalize.ts` | List/detail normalization for both trace pages |

## How it works

### Single-origin API access

`frontend/lib/api.ts` resolves the API base at call time: `NEXT_PUBLIC_API_BASE` if set, otherwise same-origin (the single-port deployment). The token is stored in `localStorage` under `rag_api_token` and attached as an `Authorization: Bearer` header on fetches. Browsers cannot set WebSocket headers, so `wsUrl` appends the token as a `?token=` query parameter, which is exactly what the server-side `verify_ws_token` accepts. This token is the Web UI's own `RAG_API_TOKEN`, never a sidecar token.

### Pages

The sidebar (`frontend/components/Sidebar.tsx`, driven by `frontend/lib/nav.ts`) lists Chat plus the seven admin pages. Notable page compositions:

- Overview (`frontend/app/overview/`): component cards, asset totals, latest traces; uses `MetricCard`, `DataTable`, and `RefreshControls` from `frontend/components/dashboard/`.
- Ingestion Traces and Query Traces: both use `DataTable`, `MetricCard`, and the `StageList` / `StageWaterfall` views in `frontend/components/dashboard/StageViews.tsx` (lazy detail expansion, matching the backend's 200-stage bounded responses).
- Data Browser: document table with `DocumentDetailView`, image thumbnails (`ImageThumb.tsx`), pagination, and `DeleteDocumentControl` for cross-store deletion.
- Ingestion Manager: `IngestionForm` (upload plus submit), `ManagedDocuments`, and live `TaskStatusView` during runs.
- Evaluation: `EvaluationForm`, `EvalReportView`, `EvalHistory`.
- Query Playground: `PlaygroundView` with mode selection and `ResultView`; deep mode streams progress through `frontend/lib/searchClient.ts`.

### Dependencies

`frontend/package.json` pins Next ^16.4, React ^19, Tailwind 3, and a markdown rendering chain of `react-markdown` with `remark-gfm`, `remark-math`, and `rehype-katex`, plus `mermaid` for diagram blocks in chat answers (`frontend/components/chat/MermaidBlock.tsx`). Icons come from `lucide-react`.

## Testing

| Gate | Command | Notes |
|---|---|---|
| Types | `(cd frontend && npm run typecheck)` | strict tsc |
| Lint | `(cd frontend && npm run lint)` | eslint-config-next |
| Unit | `(cd frontend && npm test)` | vitest run, jsdom + testing-library; colocated `*.test.ts(x)` |
| E2E (opt-in) | `(cd frontend && npx playwright install chromium && npm run e2e)` | requires `npm run build` first |

The Playwright setup (`frontend/playwright.config.ts`) runs against `tests/e2e_web/fake_api_server.py`: the real FastAPI app serving the real static export, with every backend dependency faked, so the suite needs no network, model, or sidecar. It starts two servers, one plain and one with a token for `e2e/auth.spec.ts`, and forces sequential workers because the fake backend is stateful.

## Integration points

- Build output: `(cd frontend && npm ci && npm run build)` produces `frontend/out/`, which `src/api/static.py` mounts when `serve_ui` is on. Without a build, starting with `--serve-ui` fails fast.
- Web UI smoke: `pytest tests/e2e_web -q` skips cleanly when `frontend/out/` has not been built.
- API surface: everything the frontend calls is listed on [REST endpoints](api--rest-endpoints); overview data comes from [Observability](systems--observability).

## Entry points for modification

| Change | Start here |
|---|---|
| New page | directory under `frontend/app/` plus a `NAV_ITEMS` entry in `frontend/lib/nav.ts` |
| New API call | helper module under `frontend/lib/`, using `apiFetch` |
| Chat rendering | `frontend/components/chat/` and `frontend/lib/chat/` |
| Theme | `frontend/lib/theme.ts` and `frontend/components/ThemeScript.tsx` |

## Key source files

| File | Role |
|---|---|
| `frontend/lib/api.ts` | Base URL, token, fetch and WS URL builders |
| `frontend/app/page.tsx` | Chat home entry |
| `frontend/components/Sidebar.tsx` | Navigation shell |
| `frontend/components/dashboard/StageViews.tsx` | Trace waterfall and stage lists |
| `frontend/playwright.config.ts` | Offline e2e harness |
| `frontend/package.json` | Scripts and dependency pins |
