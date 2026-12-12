# Gardener: traceability matrix

Status: **empty, no story exists yet.** This is a development-process record, not part of Gardener's model. It is not
an event: events are runtime facts about assets. This page records which story owns which interface, and which problems
and baseline sections each story serves, so that the coherence gate in `CLAUDE.md` can be run mechanically.

Rules:

- One row per story, added in the same commit as the story's PRD and design.
- **Each interface has exactly one owner story.** Two stories claiming one row is the contradiction this page exists to
  show.
- Problems are P1 to P6 of `baseline.md` section 1.2, and journey steps are those of section 1.4. Words are those of `baseline.md` section 2.
- **Ring** is the rollout ring (`baseline.md` section 8) a story is proven in. **Released in** is filled when the story ships:
  a release can be cut after any story, so it is a tag, not a plan.

## Stories

| Story | Outcome | Epic | Ring | Released in | Problems served | Journey steps | Baseline sections touched | Interfaces owned or changed | Depends on | Amendments |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

## Interfaces

Seeded from `architecture.md` section 5. The owner column is filled when the first story that introduces the interface
is created. An interface with no owner when a story needs it means the story is its owner, or the matrix is wrong.

| Interface | Kind | Defined in | Owner story |
|---|---|---|---|
| `plan` (pure function) | function | architecture 5.2, 7.1 | |
| `reclaim` (pure function) | function | architecture 5.2, 7.7 | |
| `Observe` | trait | architecture 5.3 | |
| `Write` | trait | architecture 5.3 | |
| `Remove` | trait | architecture 5.3 | |
| `Transport` | trait | architecture 5.3 | |
| `Transform` | trait | architecture 5.3 | |
| `Snapshot` | trait | architecture 5.3, 7.9 | |
| `Kind` | trait | architecture 5.3 | |
| `Source` | trait | architecture 5.3 | |
| `Bundle` | trait | architecture 5.3 | |
| `Scheduler` (read side) | trait | architecture 5.3 | |
| `Notifier` | trait | architecture 5.3 | |
| `StateStore` | trait | architecture 5.3 | |
| `Clock` | trait | architecture 5.3 | |
| the state file's tables | schema | baseline 4 | |
| the probe's framed protocol | protocol | architecture 5.4 | |
| the site configuration schema | schema | baseline 11, architecture 5.2 | |
| `prepare`, `release`, `where` | API | baseline 11 | |
| the bundle's layout | format | architecture 6.3 | |
| the HTTP API (the one interface the surfaces are clients of) | API | architecture 5.5 | |
| the MCP server's tools and resources | API | baseline 1.3, architecture 5.5 | |
| the web dashboard's pages | UI | baseline 1.3, architecture 5.5 | |
| the measurements (names, kinds, labels) | schema | architecture 10.5 | |
| the metrics extension's endpoint | API | architecture 5.7, 10.5 | |
| the host contract (liveness, readiness, stop, instance guard) | protocol | architecture 9.1 | |
| `HostTarget` (render, check, apply) | trait | architecture 5.3, 5.7 | |
