# Background tasks

Active contributors: chanity256

## Purpose

Long-running work started from the Web UI, file ingestion and evaluation runs, executes in a small thread pool rather than in the request handler. `src/api/tasks.py` provides the machinery: a SQLite-backed task store, a thread-pool manager with progress reporting, and a WebSocket channel that pushes status changes to the browser. Routes submit work and return 202 with a task id; the frontend then watches events or polls.

## Directory layout

```
src/api/
├── tasks.py              # TaskStore, TaskManager, TaskContext, TaskSubscription
├── routes/tasks.py       # task REST + WS /tasks/{task_id}/events
├── routes/ingestion.py   # upload + ingestion task submission
└── routes/evaluations.py # evaluation task submission

frontend/lib/tasks.ts     # client-side task types, polling, WS recovery
frontend/components/tasks/ # TaskStatusView, RecentTasks
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `TaskStore` | `src/api/tasks.py` | SQLite persistence, interrupted-task recovery on startup |
| `TaskManager` | `src/api/tasks.py` | Thread pool (2 workers), submit/list/get, listener fan-out |
| `TaskContext` | `src/api/tasks.py` | Passed to task functions; `progress(stage, current, total)` |
| `TaskSubscription` | `src/api/tasks.py` | Per-watcher queue bridging manager updates to asyncio |
| `TaskFailure` | `src/api/tasks.py` | Marks a finished task as failed while carrying partial results |

## How it works

```mermaid
sequenceDiagram
  participant FE as Browser
  participant R as Route (ingestion / evaluations)
  participant M as TaskManager
  participant T as Worker thread
  FE->>R: POST (files or test set)
  R->>M: submit(kind, run)
  R-->>FE: 202 {task_id}
  M->>T: run(ctx)
  T->>M: ctx.progress(stage, i, n)
  M-->>FE: WS task_event (status/detail/version)
  T-->>M: result or TaskFailure
  M-->>FE: terminal task_event, close
```

### Store and lifecycle

`TaskStore` keeps one row per task in the database at `api.tasks_db`. Statuses are `pending`, `running`, `succeeded`, `failed`; every update bumps an integer `version`. On startup `_recover_interrupted` flips tasks left in `pending`/`running` by a previous process to failed, so a crash never leaves a phantom active task. The manager creates the database lazily on first access, preserving the zero-IO guarantee of `create_app()`, and relative paths are anchored to the project root.

### Concurrency guards

Submission routes serialize with a module-level lock and check active tasks before enqueueing:

- Ingestion (`src/api/routes/ingestion.py`) rejects a new task that overlaps an active one on the same collection and the same file set, returning 409 with the conflicting task id and files. If every file in a batch fails, the task function raises `TaskFailure` so the task ends failed while still reporting per-file errors in its result.
- Evaluation (`src/api/routes/evaluations.py`) allows only one active evaluation at a time (409). Explicit test-set paths are prechecked with 422 before the active-task check; a missing default golden set is left to fail inside the task, since that is a server configuration problem.

### Event channel

`WS /api/v1/tasks/{task_id}/events` (in `src/api/routes/tasks.py`) needs no subscription frame because the task id is in the path. On connect the server authenticates at handshake (4401 close on failure), accepts, replays the current snapshot, and then pushes changes. Subscribe happens before the snapshot read so no event is lost in between; duplicate frames are dropped by comparing `version`. When the task reaches a terminal state the server closes with 1000. Unknown tasks get one `error` frame and a 4404 close.

Recovery after a disconnect needs no special protocol: the client calls `GET /api/v1/tasks/{task_id}` for the latest snapshot.

### The two producers

| Producer | Kind | Progress | Result |
|---|---|---|---|
| Ingestion | `ingestion` | per-stage counts via `ctx.progress` | files/chunks/images/failed/errors summary |
| Evaluation | `evaluation` | none (single report) | evaluation report dict |

Both routes return `TaskSubmitted` (202) wrapping the initial `TaskModel`.

## Frontend wiring

- `frontend/lib/tasks.ts` owns task types, list/snapshot fetching, and the WS-subscribe-then-poll fallback.
- `frontend/components/tasks/TaskStatusView.tsx` renders live progress during ingestion; `RecentTasks.tsx` lists recent task history on the ingestion manager page.
- The evaluation page (`frontend/app/evaluation/`) submits through `frontend/lib/evaluation.ts` and tracks the resulting task with the same helpers.

## Integration points

- Ingestion execution calls `IngestionService.ingest`, which wraps the pipeline described in the ingestion specs; deletion afterwards is coordinated across all four stores by the same route module.
- Evaluation execution calls `EvaluationService` from `src/observability/dashboard/services/evaluation_service.py`; see [Evaluation](features--evaluation).
- Traces: each ingestion run also produces an ingestion trace visible on the Ingestion Traces page ([Observability](systems--observability)).

## Entry points for modification

| Change | Start here |
|---|---|
| New task kind | a submit route using `manager.submit(kind, run)`; reuse the lock-and-409 pattern |
| Progress granularity | `TaskContext.progress` calls inside the task function |
| Event frame shape | `task_event_frame` in `src/api/routes/tasks.py` |
| Store schema or recovery | `src/api/tasks.py` |

## Key source files

| File | Role |
|---|---|
| `src/api/tasks.py` | Store, manager, subscriptions |
| `src/api/routes/tasks.py` | REST + task event WebSocket |
| `src/api/routes/ingestion.py` | Upload guard, submission, overlap 409s |
| `src/api/routes/evaluations.py` | Evaluation submission and prechecks |
| `frontend/lib/tasks.ts` | Client task helpers |
