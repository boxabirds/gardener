# Gardener: traceability matrix

Status: **empty, no story exists yet.** This is a development-process record, not part of Gardener's model. It is not
an event: events are runtime facts about assets. This page records which story owns which interface, and which problems
and baseline sections each story serves, so that the coherence gate in `CLAUDE.md` can be run mechanically.

Rules:

- One row per story, added in the same commit as the story's PRD and design.
- **Each interface has exactly one owner story.** Two stories claiming one row is the contradiction this page exists to
  show.
- Problems are P1 to P6 of `baseline.md` section 1.2, and journey steps are those of section 1.4. Words are those of `baseline.md` section 2.

## Stories

| Story | Outcome | Epic | Problems served | Journey steps | Baseline sections touched | Interfaces owned or changed | Depends on | Amendments |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

## Interfaces

Seeded from `architecture.md` section 11. The owner column is filled when the first story that introduces the interface
is created. An interface with no owner when a story needs it means the story is its owner, or the matrix is wrong.

| Interface | Kind | Defined in | Owner story |
|---|---|---|---|
| `plan` (pure function) | function | architecture 11 | |
| `reclaim` (pure function) | function | architecture 11 | |
| `Observe` | trait | architecture 11 | |
| `Write` | trait | architecture 11 | |
| `Remove` | trait | architecture 11 | |
| `Transport` | trait | architecture 11 | |
| `Transform` | trait | architecture 11 | |
| `Snapshot` | trait | architecture 11, 19 | |
| `Kind` | trait | architecture 11 | |
| `Source` | trait | architecture 11 | |
| `Bundle` | trait | architecture 11 | |
| `Scheduler` (read side) | trait | architecture 11 | |
| `Notifier` | trait | architecture 11 | |
| `Store` | trait | architecture 11 | |
| `Clock` | trait | architecture 11 | |
| the state file's tables | schema | baseline 4 | |
| the probe's framed protocol | protocol | architecture 14 | |
| the site configuration schema | schema | baseline 11, architecture 13 | |
| `prepare`, `release`, `where` | API | baseline 11 | |
| the bundle's layout | format | architecture 7 | |
