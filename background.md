# Background

Why Switchyard looks the way it does: the design decisions behind the architecture, the pitfalls that will bite you during day-to-day operation, and the migration history that explains the current shape of the codebase.

Active contributors: chanity256

## Purpose

Context pages. The features and systems pages describe *what* the project does; these pages explain *why* it is built this way, *where* it came from, and *what* to watch out for.

## Pages

| Page | Contents |
|---|---|
| `design-decisions.md` | Sidecar process isolation, default-off posture, optional dependency groups, spec-driven development, evaluation-before-tuning |
| `pitfalls.md` | Gotchas: settings.yaml drift under full pytest, `.env-*` loading, sidecar orphans, dependency hygiene, frontend rebuilds |
| `migration-context.md` | Streamlit retirement, dashboard service-layer migration, Switchyard rename, local workspace rename, storage schema evolution |

## Related pages

- Process boundaries and module layout: `../overview/architecture.md`
- Red lines and conventions: `../how-to-contribute/patterns-and-conventions.md`
- Trust boundaries: `../security.md`
