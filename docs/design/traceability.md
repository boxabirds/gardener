# Gardener: traceability matrix

Status: **the first release's stories are planned (stories 1 to 13); the rest are placeholders.** Story numbers are labels only and say nothing about order: order is the *Depends on* column. This is a development-process record, not part of Gardener's model. It is not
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
| 1 | Know the read-only build cannot write to or remove from any location | foundations-and-simulator | enables 0 to 1 | | P1, P4 | enables ring 0 and 1 | 2, 4 (rules 11 to 13), 8 | core types of the eleven words; `Observe`, `Write`, `Remove`, `Clock`; build flavours and the read-only build check | none | |
| 2 | Keep Gardener's memory in one file I can back up and restart from | foundations-and-simulator | 0, 1 | | P5, P1 | supports J1 to J10 | 2, 4 (rules 7, 9) | `StateStore`; the state's tables; the event schema; migrations; the instance lock | 1 | |
| 3 | Describe my lab in one configuration file and check it before anything runs | foundations-and-simulator | 0 | | P6, P2 | J1.1, J10.1 | 2, 11 | the site configuration schema; the policy keys; per-action modes; `check-config` | 1 | |
| 4 | Explore a lab that does not exist, with faults I choose | foundations-and-simulator | enables 0 | | P1, P4, P5 | enables ring 0 | 8 | the test kit; the fault catalogue; the scenario file format; `gardener sim` | 1 | |
| 5 | Get a complete, trustworthy answer from every machine, or a clear failure | observe-and-report | 1 | | P1, P2, P4 | J1.2 | 3, 4 (rule 3) | the probe's framed protocol; the probe binary; the local and ssh `Observe` implementations; the pinned-probe-hash check | 1, 3, 4 | |
| 6 | Recognise the models already in my store and on my machines | observe-and-report | 1 | | P2, P4 | J1.3 | 2, 5 | `Kind`; the model kind; the identity and sampled-signature algorithms | 1, 2, 5 | |
| 7 | See what a sweep found as one report, with the unattributed total first | observe-and-report | 1 | | P1, P2, P4 | J1.4 | 2 (states), 3 | `plan` (state derivation); the sweep; the report read model; the summary event | 2, 3, 6 | |
| 8 | Run Gardener as one process and ask it questions from the command line | surfaces | 1 | | P6 | J1.4, J9.1 | 1.3, 11 | the host contract; the HTTP API framework (version, identity, errors, pagination); the CLI | 2, 3, 7 | |
| 9 | See what could be reclaimed, with evidence, before anything is removed | observe-and-report | 1 | | P1, P6 | J7.1, J7.2 (advisory) | 3 (reclaim) | `reclaim`; the proposal record; the proposal log and hit rate | 7, 8 | |
| 10 | Compare Gardener's report with another count of the same lab | observe-and-report | enables 1 to 2 | | P1, P6 | enables the ring 1 exit | 8 | the compare listing format and command | 7, 8 | |
| 11 | See who owns each file and mark which models are originals | projects-and-attribution | 1 | | P2, P4 | J1.5, J1.6 | 2 (project, class) | project proposals; the project and class actions and their API resources and CLI commands | 2, 7, 8 | |
| 12 | See the state of the lab in one look on a dashboard | surfaces | 1 | | P1, P2, P6 | J1.4, J7.2, J9 | 1.3 | the dashboard's pages | 8, 9, 11 | |
| 13 | Let an AI agent explore and ask about the lab | surfaces | 1 | | P5, P6 | J1.4, J7.2, J9 | 1.3 | the MCP server's tools and resources | 8, 9, 11 | |

## Interfaces

Seeded from `architecture.md` section 5. The owner column is filled when the first story that introduces the interface
is created. An interface with no owner when a story needs it means the story is its owner, or the matrix is wrong.

| Interface | Kind | Defined in | Owner story |
|---|---|---|---|
| `plan` (pure function) | function | architecture 5.2, 7.1 | 7 |
| `reclaim` (pure function) | function | architecture 5.2, 7.7 | 9 |
| `Observe` | trait | architecture 5.3 | 1 (definition); 5 (implementations) |
| `Write` | trait | architecture 5.3 | 1 (definition) |
| `Remove` | trait | architecture 5.3 | 1 (definition) |
| `Transport` | trait | architecture 5.3 | |
| `Transform` | trait | architecture 5.3 | |
| `Snapshot` | trait | architecture 5.3, 7.9 | |
| `Kind` | trait | architecture 5.3 | 6 |
| `Source` | trait | architecture 5.3 | |
| `Bundle` | trait | architecture 5.3 | |
| `Scheduler` (read side) | trait | architecture 5.3 | |
| `Notifier` | trait | architecture 5.3 | |
| `StateStore` | trait | architecture 5.3 | 2 |
| `Clock` | trait | architecture 5.3 | 1 |
| the state file's tables | schema | baseline 4 | 2 |
| the probe's framed protocol | protocol | architecture 5.4 | 5 |
| the site configuration schema | schema | baseline 11, architecture 5.2 | 3 |
| `prepare`, `release`, `where` | API | baseline 11 | |
| the bundle's layout | format | architecture 6.3 | |
| the HTTP API (the one interface the surfaces are clients of) | API | architecture 5.5 | 8 (framework); each story owns the resources of the data it defines |
| the MCP server's tools and resources | API | baseline 1.3, architecture 5.5 | 13 |
| the web dashboard's pages | UI | baseline 1.3, architecture 5.5 | 12 |
| the measurements (names, kinds, labels) | schema | architecture 10.5 | |
| the metrics extension's endpoint | API | architecture 5.7, 10.5 | |
| the host contract (liveness, readiness, stop, instance guard) | protocol | architecture 9.1 | 8 |
| `HostTarget` (render, check, apply) | trait | architecture 5.3, 5.7 | |
| the event schema | schema | architecture 6.1 | 2 |
| the policy keys | schema | architecture 11 (rule 7) | 3 |
| the test kit, fault catalogue and scenario file format | tooling | architecture 12 | 4 |
| the proposal record and log | schema | baseline 3 | 9 |
| the compare listing format | format | baseline 8 | 10 |
| project proposals, and the project and class actions | actions | baseline 2 | 11 |
| the CLI | UI | baseline 1.3 | 8 (framework); each story owns its commands |

## Epics

Natural groupings of related features, not releases: foundations-and-simulator, observe-and-report, surfaces,
projects-and-attribution, keep-safe, make-room, provision-and-prepare, project-lifecycle, archive, history, databases,
transforms-and-summaries, other-kinds, integrations. A release is a tag cut after any story that leaves the system usable.
