# Gardener: traceability matrix

Status: **the first release is being re-cut into nine vertical slices (section Slices); stories 1 to 13 remain until each is transferred; the rest are placeholders.** Story numbers are labels only and say nothing about order: order is the *Depends on* column. This is a development-process record, not part of Gardener's model. It is not
an event: events are runtime facts about assets. This page records which story owns which interface, and which problems
and baseline sections each story serves, so that the coherence gate in `CLAUDE.md` can be run mechanically.

Rules:

- One row per story, added in the same commit as the story's PRD and design.
- **Each interface has exactly one owner story.** Two stories claiming one row is the contradiction this page exists to
  show.
- Problems are P1 to P6 of `baseline.md` section 1.2, and journey steps are those of section 1.4. Words are those of `baseline.md` section 2.
- **Ring** is the rollout ring (`baseline.md` section 8) a story is proven in. **Released in** is filled when the story ships:
  a release can be cut after any story, so it is a tag, not a plan.

## Slices

The owner decided on 13 December that stories 1 to 13, which were cut by layer, are replaced by nine vertical slices
(`baseline.md` section 1.4, "From the blueprint to stories"). Each slice is an increment of value whose design builds
just enough of each layer, and owns the layer work it lands first. An old story is deleted once every requirement and
design element of it has been transferred to a slice; until then its row below stays. Slices 4 to 9 are added to this
table by the stories that create them.

| Slice | Story id | Outcome | Epic | Ring | Problems | Journey steps or ring | Layer elements owned | Depends on | Sources (old story anchors) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 67 | Watch a synthetic asset whose hold has expired be freed safely, in the simulator | foundations-and-simulator | 0 | P1, P4, P6 | enables ring 0; exercises J7.3 to J7.5 on a synthetic asset only | the minimal model (asset, location, copy, claim, `RetirePolicy`, event, the built-in project, action `retire`, level `confirm`); synthetic recipe, creation record and content scheme; `Clock`, `SimClock`; `Observe` (definition, `Observation::complete`, trailer, capacity); `Remove` (quarantine, delete only from quarantine); the guard and core's removal checks (off switch, caps, claims, removable class, content); `StateStore`, `StateReader`, `MemoryStore`; the event schema, event-name registry and `Evidence::digest`; `plan` first form (`Step::Retire`) and the one `is_stale`; the approval binding; the retire executor and `measure_freed`; the one-location sweep; the removal report; `SimWorld`, `SimFleet`; the Observe, Remove and StateStore contract suites; the core dependency check, vocabulary and hidden-time scans | none | story 1: model.core_types, capability.observe, capability.remove, capability.clock, build.checks (core dependencies only); PRD model.vocabulary, model.independence, model.claim_expires, model.class_evidence (unclassified as original), capability.separate, capability.reason, observe.complete, observe.trailer, observe.capacity, remove.guard_required, remove.guard_refetchable (as synthetic only), remove.inside_root, remove.not_link, remove.matches_manifest, remove.recheck, remove.quarantine_first, remove.core_enforced, clock.reproducible, clock.no_hidden_time, ci.core_dependencies, ci.core_dependencies_named. Story 2: store.interface, store.event_schema, store.observation (per-copy recording); PRD history.change_with_event, history.event_content, history.append_only, history.outlives_bytes, history.assets_immutable, history.summary_event, history.change_events, copy.observation_only. Story 4: kit.world (one location), kit.clock, kit.contract; PRD sim.no_real_locations, sim.clock, sim.looking, sim.contract_suite. Story 7: plan.states (stale, claimed), sweep.run (order of passes, `sweep.completed`); PRD sweep.unobserved_no_conclusion, record.summary_event, record.event_per_change. Placeholder 42: a hold as a claim of origin person with an end. Placeholder 16: the removal chain in ring 0 |
| 2 | 68 | See a synthetic asset's removal refuse, wait or undo itself under every fault, in the simulator | foundations-and-simulator | 0 (completes it) | P1, P4, P5 | enables ring 0 (its exit's test line) | `Verify` and the two simulated verifiers; the guard's second slot, `VerifiersDisagree`, `VerifierSlotMismatch`, recent-write period; `OpenState` and the location's held-open and recent-write checks; `Remove::restore`; `record_observation_failure` and `observation.failed`; `DetachAsset`, `Restore`; the executor under faults (defer, restore, detach, shortfall); the fault list (ten faults) and fault plan; the in-code scenario runner, expectations and `sim.*` events; seeded generators, the property harness and the ring-0 invariants; the Verify contract suite | 67 | story 1: PRD remove.two_verifiers, remove.not_open, remove.not_recent, observe.success_not_evidence; design TC-14, TC-31, TC-35, TC-36, TC-38, TC-41. Story 2: PRD history.failed_observation; store.observation (failure recording). Story 4: kit.faults (unreachable, lying_success, truncated, bit_flip, snapshot_keeping, changes_between as content change, wrong_class, lying_verification), kit.runner (in code), kit.generators; PRD sim.run (in code), sim.repeatable, sim.steps, sim.expectations, sim.fault_recorded, fault.window, fault.unreachable, fault.lying_success, fault.truncated, fault.bit_flip, fault.snapshot_keeping, fault.changes_between, fault.wrong_class, fault.lying_verification, sim.fault_list_covered, sim.generators, sim.property_seed. Placeholders 29 and 41 in ring 0 |
| 3 | 69 | Describe the lab in one checked file, drive the simulated removal from the command line, and pick up where it left off after a restart | foundations-and-simulator | 0 | P5, P6, P2 | J1.1, J10.1; enables ring 0 driven from files | the SQLite `StateStore`; the tables `location`, `asset`, `copy`, `claim`, `action`, `event`, `project`, `schema_migration` and their triggers; migrations, `state.created`, `state.migrated`; the instance lock; restart continuity and `copy.missing_from_quarantine`; the site configuration schema (first form: locations with access `simulated`, `[simulation]`, `[policy]`); the policy-key registry and the seven keys of slices 1 and 2; `check-config` and its codes; the example and fixtures; the CLI framework (registry, global options, `Access` NoState, ReadState in process, RecordsState), exit statuses (Success, Finding, Refused, Unusable, Internal); `gardener sweep --once`, `gardener report`; the simulated world file; the scenario file format and `gardener sim` | 67, 68 | story 2: store.file, store.lock, store.schema, store.migrations; PRD state.single_file, state.crash_safe, state.clean_stop, state.readers, state.private_file, state.permissions_warning, state.local_disk_only, state.foreign_file, state.one_writer, state.lock_released, history.tamper_refused, migrations.forward, migrations.event, migrations.refuse_newer, migrations.failure_atomic, migrations.drift. Story 3: site.schema (first form), site.policy_keys (registry, value forms, required), site.validation, site.check_command, site.example; PRD config.single_file, config.check_command, config.no_effects, config.one_reading, config.exit_status, config.machine_readable, config.unreadable, config.version, config.no_store, config.location_facts, config.location_names, config.location_paths, config.policy_known, config.policy_value, config.policy_required, config.no_secrets, config.example, config.invalid_examples. Story 4: kit.scenario, kit.command, the shipped lab; PRD sim.run, sim.exit_status, sim.no_overwrite, sim.state_left, sim.labelled, sim.scenario_file, sim.scenario_check, sim.lab_valid, sim.faults_listing, sim.shipped_lab. Story 7: cli.sweep_report; PRD report.command, sweep.concurrent_sweep. Story 8: cli.framework (registry, global options, access NoState, ReadState in process, RecordsState), cli.output; PRD cli.one_command, cli.output_formats, cli.json_clean, cli.exit_statuses, cli.error_reason, cli.no_daemon_commands, cli.consistent_commands, cli.source_stated (state file only) |

Placeholders absorbed by slices 1 to 3: 42 (the model of a hold; the command to set one stays in 42), 16 (the removal
chain in ring 0; its proof on a real filesystem is slice 6), 29 and 41 (the guard and the two verifiers in ring 0; their
proof on real filesystems is slice 6).

**Amendments made for slices 1 to 3 (13 December, under the owner's standing approval for integrity fixes).** Baseline
rule 12 (for a synthetic asset the two verifiers check the copy against its creation identity), rule 13 (synthetic assets
may be removed, through quarantine) and the glossary term synthetic asset. Architecture 5.3 (`Remove` gains restore;
`Verify` added; `Kind` supplies the guard only once a kind has guard facts of its own), 6.1 (a table is created by the
first story that uses it), 7.5 (synthetic assets and restore on a refused delete), 10.3 (one location's observation is
held in memory in the first release; streaming is a later story; no file-count cap) and 14 (the synthetic content scheme
and the slices' policy keys). Slice 2 amends slice 1's interfaces additively (the guard's second slot and recent-write
period, `ObservedEntry.open_state`, `Remove::restore`, `record_observation_failure`, two mutations, `RetirePolicy`'s
recent-write period); affected: story 67.

## Stories

The rows below are the layer stories being replaced. A row is removed when its story is deleted.

| Story | Outcome | Epic | Ring | Released in | Problems served | Journey steps | Baseline sections touched | Interfaces owned or changed | Depends on | Amendments |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Know the read-only build cannot write to or remove from any location | foundations-and-simulator | enables 0 to 1 | | P1, P4 | enables ring 0 and 1 | 2, 4 (rules 11 to 13), 8 | core types of the eleven words (a watermark is a `UsedShare` of physical capacity); `Observe`, `Write`, `Remove` (two operations: quarantine, and delete only for a quarantined copy), the guard and core's removal checks (off switch, caps, claims), `Clock`; build flavours and the read-only build check | none | amended after the owner's ten amendments (commit 5ffb31d): used-share watermark; two `Remove` operations with the caps, off switch and claims check enforced in core; read-only defined (probe's own temporary folder the sole exception); contract suites owned by the first implementing story |
| 2 | Keep Gardener's memory in one file I can back up and restart from | foundations-and-simulator | 0, 1 | | P5, P1 | supports J1 to J10 | 2, 4 (rules 7, 9) | `StateStore`; the state's tables; the event schema; migrations; the instance lock | 1 | the state has ten tables: the nine of the concepts and `schema_migration` (bookkeeping), as baseline and architecture now list them;  after the owner's decisions of 12 December: the newest-first, cursor-paged event read (`StateReader::events_newest_first`, store.event_cursor) is added without changing `events`; the first complete observation of a location is one summary event marked as the first look and no per-copy events (store.first_look; architecture 6.1); a rebuilt state's next observation of each location is again a first look; the product requirements gained `history.first_look` and `history.events_newest_first` |
| 3 | Describe my lab in one configuration file and check it before anything runs | foundations-and-simulator | 0 | | P6, P2 | J1.1, J10.1 | 2, 11 | the site configuration schema; the policy keys (including `reclaim.comparison_window`, `api.request_timeout`, `api.concurrent_requests_max`, `[api] listen`, `[kinds.model] manifest_name`); per-action modes; `check-config` | 1 | a watermark is the used share of physical capacity (settled, no longer a point for the owner); algorithm constants (sampling block size and sample count, display bounds) are not policy keys and are listed on architecture section 14; quarantine mode uses `Remove`'s quarantine operation only |
| 4 | Explore a lab that does not exist, with faults I choose | foundations-and-simulator | enables 0 | | P1, P4, P5 | enables ring 0 | 8 | the test kit; the fault list; the scenario file format; `gardener sim`; the `Observe` contract suite | 1, 2, 3 | owns the `Observe` contract suite as the first implementing story;  the anchor `sim.catalogue_covered` is now `sim.fault_list_covered` (the word catalogue is gone from the story's text; the section key `sim_catalogue_covered` and the design summary line, which the tool cannot rewrite, still carry it) |
| 5 | Get a complete, trustworthy answer from every machine, or a clear failure | observe-and-report | 1 | | P1, P2, P4 | J1.2 | 3, 4 (rule 3) | the probe's framed protocol; the probe binary; the local and ssh `Observe` implementations; the pinned-probe-hash check; `gardener observe` | 1, 2, 3, 4 | applied after review: story 1 gained entry type, open state, inline content, inline names, raw-byte paths; story 2 gained the matching copy and location record fields; then, after the owner's ten amendments: read-only defined (probe's own temporary folder the sole exception), protocol constants are algorithm constants listed on architecture section 14, the `Observe` contract suite is story 4's and story 5's implementations pass it;  after the owner's decisions of 12 December: `observe_and_record` records a location's first complete observation as its first look (story 2) and a failure never ends a first look; the design gained the first-look test cases |
| 6 | Recognise the models already in my store and on my machines | observe-and-report | 1 | | P2, P4 | J1.3 | 2, 5 | `Kind`; the model kind; the identity and sampled-signature algorithms; the copy views, `gardener copies`, `GET /copies`, `GET /assets/{id}/copies` | 1, 2, 5 | applied after review: story 3 gained `[kinds.model] manifest_name`; story 5's protocol gained inline small-file content (version bump); story 2 gained detach and mark-verified; then, after the owner's ten amendments: the copy state `in-flight` is `changing` and the `Kind` grouping noun `unit` is `folder`; the sampling block size and sample count are algorithm constants carried in each signature, not policy, listed on architecture section 14; the use of `candidate` for a copy matched by signature clashed with the glossary's `candidate` (a reclaim candidate); the owner decided on 12 December that it is `unverified`;  after the owner's decisions of 12 December: `candidate` is `unverified` throughout (the enum `Candidate` is `Unverified`, `candidate_count` is `unverified_count`, `NotACandidate` is `NotUnverified`, the anchors `recognise.sampled_candidate`, `recognise.candidate_not_proof` and the design anchor `recognise.candidates` are `recognise.sampled_unverified`, `recognise.unverified_not_proof` and `recognise.unverified`), the anchor `recognise.copy_in_flight` is `recognise.copy_changing`, and `changing` and `unverified` are baseline glossary terms; the sampling block length and sample count are listed on architecture 14 with this story as owner, and no story states their values |
| 7 | See what a sweep found as one report, with the unattributed total first | observe-and-report | 1 | | P1, P2, P4 | J1.4 | 2 (states), 3 | `plan` (state derivation); the sweep; the report read model; `sweep.completed`; `gardener sweep`, `gardener report`, `GET /report`, `GET /sweeps/{correlation}/changes` | 2, 3, 6 | the summary event is story 2's; after the owner's ten amendments: a sweep is started by the daemon's own timer, never the operating system's; read-only defined as in story 1;  after the owner's decisions of 12 December: `candidate` is `unverified` (the anchor `report.candidates_not_counted` is `report.unverified_not_counted`); the changes view lists each location's first look as one line (`FirstLook`) and no per-file appeared lines; only the daemon's own timer starts a sweep of a running daemon (the one-off sweep needs no daemon holding the state) |
| 8 | Run Gardener as one process and ask it questions from the command line | surfaces | 1 | | P6 | J1.4, J9.1 | 1.3, 11 | the host contract; the HTTP API framework (version, identity, errors, pagination and clamping, channels, `Access::Answers`, the resource registry, `PostSweepHook` and its registry, the static-asset hook, `hostile-ranges.json`); the CLI framework and exit statuses (including `Incomplete`); `gardener daemon`, `health`, `status`, `version`, `locations`, `assets`, `events`, `state backup`; `GET /status`, `/locations`, `/assets`, `/events`, `/health/*` | 2, 3, 7 | after the owner's ten amendments: the sweep is started by the daemon's own timer; read-only defined as in story 1;  after the owner's decisions of 12 December: only the daemon's own timer starts a sweep, and a request-a-sweep resource is the later story 66; `GET /events` and `gardener events` list newest first, resumed by story 2's cursor; the listener is plain HTTP (TLS is a proxy the site runs), with no network listener unless `[api] listen` names one; an AI agent with a shell is a recorded known limit; the owner's four questions are now recorded decisions |
| 9 | See what could be reclaimed, with evidence, before anything is removed | observe-and-report | 1 | | P1, P6 | J7.1, J7.2 (advisory) | 3 (reclaim) | `reclaim`; the proposal record, log and hit rate; `ReclaimHook`; `gardener reclaim`; `GET /reclaim-proposals`; the events `reclaim.*`; crate `gardener-reclaim` | 2, 6, 7, 8 | after the owner's ten amendments: `AdviceOnly` is `ProposalOnly`; `Standing` is `LocationOutcome`; standing proposal is open proposal; `unit` is copy view; a later removal is a quarantine through `Remove`, with caps, off switch and claims enforced in core;  after the owner's decisions of 12 December: `candidate` as an unverified copy is `unverified` (`OnlyCandidate` is `OnlyUnverified`; `candidate` in the reclaim sense, a copy reclaim could retire, is unchanged); every proposal fails baseline rule 13 today, the headline reads could free up to X if removal were enabled, proposals stay advisory, and the hit rate shows whether rule 13 should be widened and widens nothing |
| 10 | Compare Gardener's report with another count of the same lab | observe-and-report | enables 1 to 2 | | P1, P6 | enables the ring 1 exit | 8 | the compare listing format; `gardener compare check, format, explain, history` (`explain` and `history` go beyond the first plan and are separable); the events `compare.*`; crate `gardener-compare` | 7, 8 | after the owner's ten amendments: `Settled` is `Closed`, `Standing` is `Closure`, `unsettled` is `open`; recording or explaining a comparison is an answer;  the owner's decision of 12 December: `compare explain` and `compare history` stay in the first release (they remain separable) |
| 11 | See who owns each file and mark which models are originals | projects-and-attribution | 1 | | P2, P4 | J1.5, J1.6 | 2 (project, class) | project proposals by path prefix; a person's answers (adopt, reject, edit, merge, split, release, reconsider, state a class); `ProjectHook`; `gardener projects`, `gardener class`; `GET /projects`, `/project-proposals`, `/class-questions` and the answer forms; the events `project.*`, `asset.class_stated`; crate `gardener-project` | 2, 7, 8 | after the owner's ten amendments: `Standing` of locations renamed `ObservedLocations`; a person's project replies are "answers" and never the action `adopt`;  after the owner's decisions of 12 December: an AI agent with a shell can run the CLI's answers (for example `gardener projects adopt`) as the owner's user, accepted as a known limit of the first release; proposals stay one per folder under a root and depth is judged after the first real sweep; `candidate` is `unverified` in the test strategy |
| 12 | See the state of the lab in one look on a dashboard | surfaces | 1 | | P1, P2, P6 | J1.4, J7.2, J9 | 1.3 | the dashboard's pages (under `/dashboard/`), its page manifest and its command-text table | 8, 9, 11 | after the owner's ten amendments: `in-flight` shown as `changing`; the advice-only line is the proposal-only line; display bounds are display constants on architecture section 14;  after the owner's decisions of 12 December: `candidate` is `unverified` on the copies page and its filters; the dashboard listener is plain HTTP behind the site's own TLS proxy; the reclaim page headline says could free up to X if removal were enabled and shows the hit rate as the measure for widening rule 13; events are shown newest first; first looks are shown as one line each |
| 13 | Let an AI agent explore and ask about the lab | surfaces | 1 | | P5, P6 | J1.4, J7.2, J9 | 1.3 | the MCP server's tools (eighteen, read-only) and resources; the surface parity test crate | 8, 9, 11, 12 | after the owner's ten amendments: `STANDING_STATEMENT` is `DATA_NOTICE`; `in-flight` is `changing`; the document summary still says nineteen tools (the tool cannot edit a summary) and the overview states eighteen;  after the owner's decisions of 12 December: the `copy_state` values are verified, unverified, untracked and changing; the events tool reads newest first with the cursor of story 8 (eighteen tools still); the known limit of an AI agent with a shell is recorded beside the structural proofs; the reclaim wording and first-look lines follow stories 9 and 7 |

## Placeholders

Stories that exist only as shells. Each is fleshed out (PRD, design, this matrix's full row, the coherence gate) when it is
next in line, and only then. *Ring* is where it is proven; *later* means after the rings the first release uses.

| Story | Outcome | Epic | Ring | Journey steps or reason |
|---|---|---|---|---|
| 14 | Bring an existing store into Gardener without moving a file | keep-safe | 2 | adopt (architecture 13) |
| 15 | Copy an original to the store and know it is verified | keep-safe | 2 | J8.2 to J8.4 |
| 28 | Prove writes are safe with a synthetic asset on every location | keep-safe | enables 2, 3 | canary (architecture 10.5) |
| 41 | Check every copy twice, with two independent verifiers | keep-safe | enables 2 | baseline 4 rule 12 |
| 49 | Copy large files between machines at link speed | keep-safe | 2 | transport (architecture 7.11) |
| 16 | Remove a synthetic asset safely on a real filesystem | make-room | 3 | J7.4 on synthetic assets |
| 29 | Refuse to remove anything that fails the safety guard | make-room | 3 | the guard (architecture 5.3) |
| 42 | Hold an asset so it is never removed | make-room | enables 4 | manual holds as claims; rule 13 |
| 50 | Prove a model is refetchable from its publisher's checksums | make-room | enables 4 | architecture 7.12; rule 11 |
| 56 | Quarantine a refetchable copy and bring it back | make-room | 4 | J7.4 |
| 60 | Approve a reclaim batch in one reading | make-room | 4 | J7.3 |
| 62 | Free space for real after the quarantine period | make-room | 5 | J7.4 |
| 64 | Know what a removal really freed | make-room | 4, 5 | J7.5 |
| 17 | Start a project with its assets in place | provision-and-prepare | later | J2 |
| 30 | Fetch a model from its publisher once | provision-and-prepare | later | J2.4 |
| 43 | Have a job's assets ready before it starts | provision-and-prepare | later | J3.2, J3.3 |
| 51 | See what a job used and produced | provision-and-prepare | later | J3.4, J3.5 |
| 57 | Ask where an asset already is | provision-and-prepare | later | where (baseline 11) |
| 18 | Pause a quiet project and keep its originals safe | project-lifecycle | later | J4 |
| 31 | Resume a paused project and see what changed | project-lifecycle | later | J5 |
| 19 | Finish a project and stop new claims on it | archive | later | J6.1 |
| 32 | Review what to keep, archive, summarise or discard | archive | later | J6.2 |
| 44 | Archive a project to a bundle that outlives Gardener | archive | later | J6.3 |
| 52 | Retire a finished project's working data | archive | later | J6.5 to J6.7 |
| 58 | Restore an archived project | archive | later | J5, J6 |
| 20 | Ask what a project used and produced | history | later | J9 |
| 33 | Ask which projects used a version of an asset | history | later | J9 |
| 45 | Ask who approved a removal and on what evidence | history | later | J9 |
| 53 | See a project's timeline | history | later | J9 |
| 21 | Recognise the databases on my machines | databases | later | J1.3 |
| 34 | Protect a database with a verified snapshot | databases | later | J8 |
| 46 | Refuse a database on a network filesystem | databases | later | J8 |
| 54 | Archive a database safely, with a proposed writer stop | databases | later | J6 |
| 22 | Store copies in less space without changing them | transforms-and-summaries | later | J6.3 |
| 35 | Summarise a finished project's logs | transforms-and-summaries | later | J6.4 |
| 23 | Track datasets | other-kinds | later | J1.3 |
| 36 | Track container images | other-kinds | later | J1.3 |
| 47 | Track lake assets | other-kinds | later | J1.3 |
| 24 | Propose projects from jobs and claims, not only folders | projects-and-attribution | later | J1.5 |
| 37 | See each project's space against its budget | projects-and-attribution | later | J2.1 |
| 25 | See what a policy change would do before applying it | foundations-and-simulator | later | J10.2 |
| 38 | Switch each action between off, shadow, propose, quarantine and apply | foundations-and-simulator | enables 2 | architecture 13 modes |
| 26 | Answer a proposal from the dashboard as a person | surfaces | enables 2 | J1.5, J7.3, J8.2; needs person authentication (architecture 10.2) |
| 66 | Ask a running daemon for a sweep now | surfaces | later | the owner's decision of 12 December: in the first release only the daemon's own timer starts a sweep; this story adds a request-a-sweep resource and command that need an authenticated person (architecture 5.5, 10.2) |
| 39 | Let an AI agent prepare assets and declare results | surfaces | later | J3 |
| 27 | Let Nomad jobs prepare their assets | integrations | later | J3.2 |
| 40 | Make claims from Nomad's job list | integrations | enables 4 | claims for rule 13 |
| 48 | Expose metrics to Prometheus | integrations | later | architecture 10.5 |
| 55 | Run Gardener under systemd | integrations | later | host extension |
| 59 | Run Gardener as a Nomad job | integrations | later | host extension; check the scheduler's behaviour first (architecture 9.1) |
| 61 | Run Gardener on Kubernetes | integrations | later | host extension |
| 63 | Run a command with its assets ready, with no scheduler | integrations | later | baseline 7, standalone runner |
| 65 | Receive proposals in chat or email | integrations | later | notifier |

## Interfaces

Seeded from `architecture.md` section 5. The owner column is filled when the first story that introduces the interface
is created. An interface with no owner when a story needs it means the story is its owner, or the matrix is wrong.

| Interface | Kind | Defined in | Owner story |
|---|---|---|---|
| `plan` (pure function) | function | architecture 5.2, 7.1 | 67 (first form: `Step::Retire`, the one `is_stale`); the ring-1 derivations of old story 7 move to the slices that need them |
| `reclaim` (pure function) | function | architecture 5.2, 7.7 | 9 |
| `Observe` | trait | architecture 5.3 | 67 (definition, the simulated implementation and the `Observe` contract suite); 68 adds `open_state`; the local and ssh implementations go to slice 4 |
| `Write` | trait | architecture 5.3 | slice 6 (definition, implementations and contract suite); old story 1 until slice 6 is created |
| `Remove` (quarantine, delete, restore), its guard and core's removal checks | trait | architecture 5.3, baseline rule 13 | 67 (definition with quarantine and delete, the guard, core's checks, the simulated implementation and the `Remove` contract suite); 68 (restore, held-open and recent-write checks, the guard's second verification); the real implementations go to slice 6 |
| `Verify` (one verifier per implementation) | trait | architecture 5.3, baseline rule 12 | 68 (definition, simulated verifiers, contract suite); real verifiers go to slices 4 and 6 |
| `Transport` | trait | architecture 5.3 | |
| `Transform` | trait | architecture 5.3 | |
| `Snapshot` | trait | architecture 5.3, 7.9 | |
| `Kind` | trait | architecture 5.3 | 6 |
| `Source` | trait | architecture 5.3 | |
| `Bundle` | trait | architecture 5.3 | |
| `Scheduler` (read side) | trait | architecture 5.3 | |
| `Notifier` | trait | architecture 5.3 | |
| `StateStore` (including the newest-first, cursor-paged event read) | trait | architecture 5.3 | 67 (trait, `MemoryStore`, contract suite); 68 (`record_observation_failure`); 69 (the SQLite implementation); the newest-first read goes to slice 4 |
| `Clock` | trait | architecture 5.3 | 67 (trait, `SimClock`); the production clock goes to slice 4 |
| the state file's tables | schema | baseline 4 | 69 (`location`, `asset`, `copy`, `claim`, `action`, `event`, `project`, `schema_migration`); `relation` and `database` go to the first slice that uses them |
| the probe's framed protocol | protocol | architecture 5.4 | 5 |
| the site configuration schema | schema | baseline 11, architecture 5.2 | 69 (first form); slice 4 adds access kinds, probe pins, extensions, watermarks, per-location scope, modes; slice 5 kinds; slice 7 `[api] listen` |
| `prepare`, `release`, `where` | API | baseline 11 | |
| the bundle's layout | format | architecture 6.3 | |
| the HTTP API (the one interface the surfaces are clients of) | API | architecture 5.5 | 8 (framework); each story owns the resources of the data it defines |
| the MCP server's tools and resources | API | baseline 1.3, architecture 5.5 | 13 |
| the web dashboard's pages | UI | baseline 1.3, architecture 5.5 | 12 |
| the measurements (names, kinds, labels) | schema | architecture 10.5 | |
| the metrics extension's endpoint | API | architecture 5.7, 10.5 | |
| the host contract (liveness, readiness, stop, instance guard) | protocol | architecture 9.1 | 8, moving to slice 7; the instance guard (the lock) is 69's |
| `HostTarget` (render, check, apply) | trait | architecture 5.3, 5.7 | |
| the event schema (including the `first look` evidence label of `observation.summary`) | schema | architecture 6.1 | 67 (schema, registry, the events of the removal chain); 68 and 69 add events; the `first look` label goes to slice 4 |
| the policy keys | schema | architecture 11 (rule 7) | 69 (registry, value forms, and the seven keys of slices 1 and 2); later slices add their keys there |
| the test kit, fault list and scenario file format | tooling | architecture 12 | 67 (simulated world and fleet, `SimClock`, contract suites); 68 (fault list, in-code runner, generators); 69 (scenario file format, world file, `gardener sim`) |
| the proposal record and log | schema | baseline 3 | 9 |
| the compare listing format | format | baseline 8 | 10 |
| project proposals, and the project and class answers | answers | baseline 2 | 11 |
| the CLI | UI | baseline 1.3 | 69 (framework: registry, global options, access NoState, ReadState in process, RecordsState, exit statuses Success, Finding, Refused, Unusable, Internal); the daemon read route and further statuses go to slice 7; each slice owns its commands |
| `Evidence::digest` | function | architecture 7.6 | 67 |
| the approval binding (a person's confirmation bound to an evidence digest) | function | architecture 7.6 | 67 |
| `PostSweepHook` and its registry; the static-asset hook; `hostile-ranges.json`; `Access` and `ExitStatus` | API | architecture 5.5, 9.1 | 8 |
| the API resources of the data a story defines (`/copies` 6, `/report` and `/sweeps` 7, `/reclaim-proposals` 9, `/projects`, `/project-proposals`, `/class-questions` 11, `/status`, `/locations`, `/assets`, `/events` (newest first, resumed by a cursor), `/health/*` 8) | API | architecture 5.5 | the story named |

## Epics

Natural groupings of related features, not releases: foundations-and-simulator, observe-and-report, surfaces,
projects-and-attribution, keep-safe, make-room, provision-and-prepare, project-lifecycle, archive, history, databases,
transforms-and-summaries, other-kinds, integrations. A release is a tag cut after any story that leaves the system usable.
