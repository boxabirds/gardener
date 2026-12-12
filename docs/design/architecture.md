# Gardener: architecture proposal (revision 2)

Status: **proposal, for the owner's review. Nothing here is decided until it is agreed.** This revision starts from the
problems the owner stated on 11 Dec 2026, and replaces the first draft. `baseline.md` fixes the vocabulary and the
boundaries (amended on 11 Dec 2026 with the owner's approval; section 3 records what changed) and this page fixes the
seams: the abstractions, the crate layout, the safety protocol, testing, and the replacement of a site's existing
scripts. The baseline wins wherever the two differ. Like every page here it names no real machine, address or path.

## 1. The problems

A small lab of machines runs experiments all the time. The experiments need large amounts of disk and other assets, and
produce similar amounts. Projects pause for a long while, blocked on a person's capacity or feedback, and some finish and
must be archived. Disk space is the main headache: without something that owns it, it fills with models, logs and other
exhaust. The wish: a controller, with a person in the loop, that provisions a project's data resources, archives its
results, and keeps history easy to reach: "what were the results for X", "which version of Y did Z use, and when".

| # | Problem | Evidence (first site's survey, `baseline.md` section 9, and its own notes) | What good looks like |
|---|---|---|---|
| P1 | **Disk fills with data nobody can safely remove.** | Over 1.8 TiB of models in the agreed folder and 1.3 TiB more in caches and project folders; the same finished models on three machines; a machine at 90% full with over 400 GiB of finished-trial models. Cleaning happens at a crisis, by hand, from a list that can be wrong: a folder listed as finished was a live engine's pack | Headroom is a standing property. A ranked, safe list of reclaimable bytes always exists. Removing is a decision, not an investigation |
| P2 | **No byte has an owner.** | On four of seven machines most model files had never been through the store | Every byte belongs to a project or is visibly *unattributed*; the unattributed total is the headline number and it falls |
| P3 | **Projects pause and finish with no ending.** | Projects hold working data for weeks; finished ones are not archived; reactivating is re-provisioning by hand | Pause, finish, archive and reactivate are named transitions, each a short proposal |
| P4 | **Irreplaceable outputs sit on one machine.** | Fine-tunes, merges and checkpoints existed only where made; the last backup was older than some of them | An original never has fewer copies than policy says, and the report says when it does |
| P5 | **History is gone.** | "What were the results for X?" and "which version of Y did Z use, and when?" cannot be answered; assets are fetched by hand and nothing records use | Both are one command, answered from a record that outlives the bytes |
| P6 | **A person's attention is the scarcest resource.** | A sound written policy failed because following it was slower than ignoring it | Decisions arrive batched, each decidable in one reading; silence means "do nothing"; the happy path beats hand-copying |

Every design choice below is checked against these six. A feature that serves none of them is not in scope.

## 2. What Gardener is not

- **Not a controller of machines. A controller of the data on them.** Which machine runs a job, when, with which GPU,
  stays the scheduler's. "Provisioning a project" means its data workspace and assets, not its compute. The moment
  Gardener decides where a job runs, it duplicates what the owner said must not be rebuilt (section 12).
- **Not an interpreter of results.** It can say where a project's results are, what produced them and when. What
  "accuracy was 0.83" means is for the person or agent reading the results.
- **Not a backup system.** It keeps one promise: an original has the copies its policy requires.

## 3. What changed in `baseline.md`

The baseline had nine words and two classes. The owner approved these changes on 11 Dec 2026 and they are in the
baseline now; this section is their record, with the reasons.

1. **A tenth word: Project.** The holder of claims and the owner of produced assets. A project has a state (`declared`,
   `active`, `paused`, `finished`, `archived`), a workspace (a location and a budget), a template (what it needs, what
   it produces, and what to do with each kind of output at the end: its **disposition**: `keep`, `archive`, `summarise`
   or `discard`). Every claim belongs to a project. Anything not yet adopted belongs to the built-in `unattributed`
   project.
2. **Class is by cost of loss: three, not two.** `refetchable` (a download away), `regenerable` (made here, remakeable
   at a cost), `original` (cannot be remade). The baseline's two classes cannot say what to do with finished media or
   intermediate checkpoints. The first site's own data strategy already uses three.
3. **The state outlives the bytes, and history is durable.** A retired copy and an archived project leave their
   record for good. The baseline's "a lost state file costs history, not correctness" no longer holds, because history
   is now a purpose. Each project's provenance is written into its archive bundle, and the state file is treated as an
   original.
4. **A copy has an encoding and can be earmarked.** An encoding says how the bytes on disk relate to the asset's content
   (raw, or a lossless compression). *Earmarked for removal at T* is a marker on a copy that has been chosen for removal but whose
   bytes are still there (section 8). Neither adds a concept: both are attributes of a copy.
5. **An eleventh word: Database** (12 Dec 2026). Live data with a writer Gardener does not control, changed in place, not
   copyable as files, bound to local disk, verified by the engine, and authoritative in its live form. It is not an asset;
   its snapshots are (section 19).
6. **"Catalogue" is "state"; a glossary of terms that are not concepts** (12 Dec 2026). "Catalogue" was a synonym I
   introduced for the baseline's state. The baseline now defines exhaust, summary, bundle, history, workspace, budget,
   watermark and provenance once.

## 4. Rules that decide the shape

1. **Planning is a pure function; effects are somewhere else.** `plan(world, policy, now) -> Plan` does no I/O and reads
   no clock. A plan is data: it can be printed (the dry run), stored, compared, approved and replayed.
2. **Capability by type.** Observing, writing and removing are separate traits. A step is handed only what its action
   needs. "The observe-only daemon changes nothing" is then checked by the compiler, not promised.
3. **The safety protocol lives in core, once.** Write to a temporary name, verify, rename, never overwrite; remove only
   after another copy is read back and matches, re-checked at the moment of removal. Adapters are dumb.
4. **An adapter's report of success is not evidence.** A copy is true because it was read back and matched; an inventory
   is complete because it ends in a matching count. The first site has a machine whose `ssh` reports success for
   every command, a missing file included.
5. **Approvals bind to evidence.** An approval names the exact copy and the verification it was given on. If the next
   sweep sees anything different, the approval is void and the proposal is made again.
6. **The state is separate from storage and outlives it.** (From Rucio's design, `pocs/baby-rucio-poc-1.md`.) Removing
   bytes never removes the record of them.
7. **Structured records are lossless forever; only unstructured exhaust may be lossy.** Provenance, manifests, events and
   declared results are never summarised. The failure to design against is a summary that drops the fact a later "which
   version did Z use" needs.
8. **Observation over declaration.** Projects, like copies, are first *proposed from what is seen* (folder layout, job
   names) and confirmed by a person. A system that needs every project written up first repeats the policy that failed.

## 5. Layers

```
 PEOPLE / AGENTS                                         SCHEDULER (Nomad, Kubernetes, or none)
   inbox, CLI, API: approve, object, ask history          job list -> claims;  prepare / release / where
        |                                                       |
 +------v-------------------------------------------------------v--------------------------+
 | PROJECT LAYER   lifecycle state machine, templates, budgets, attribution, dispositions    |  new
 +-------------------------------------------------------------------------------------------+
 | RECLAIM         a watermark crossing -> ranked proposals ("up to X freed, risk Y")        |  new
 | PLAN FUNCTION   world + policy + now -> plan        (pure; it never places compute)       |
 | EXECUTOR        re-check, act through capabilities, verify, record; approvals bind        |
 +-------------------------------------------------------------------------------------------+
 | STATE (outlives bytes): assets, versions, copies, projects, claims,                        |
 |   relations (uses, produced, derived-from, requires, snapshot-of), events                 |
 | HISTORY         read model over the state: used, uses, outputs, timeline                 |  new
 +-------------------------------------------------------------------------------------------+
 | ADAPTERS  Observe | Write | Remove | Snapshot | Transport | Transform | Kind | Source |   |
 |           Bundle | Scheduler (read side) | Notifier | Store | Clock                       |
 +-------------------------------------------------------------------------------------------+
```

## 6. Project lifecycle

Each transition is a plan step with an approval level. The defaults are proposals, and the first run of any transition at
a site is `confirm` whatever the policy says (`baseline.md` section 2, approval level).

| Transition | Trigger | What happens | Default approval |
|---|---|---|---|
| declared to provisioned | a person, a template, or a proposal from observation ("these folders and jobs look like one project: adopt?") | create the workspace, set the budget, place what the template names, create claims | confirm |
| active to paused | a person, or a proposal after inactivity | release caching claims, protect originals, keep or compact the workspace | announce |
| paused to active | a person, or a job's `prepare` | place the working set again, verify | automatic |
| active to finished | a person | no new claims expected | confirm |
| finished to archived | follows finished | the archive procedure of section 7; then proposals to retire the working data | confirm |
| archived to active | a person | restore from the bundle, verify | confirm |

## 7. Archiving

Archiving is a **composite** of three of the four transformations the owner named (section 10): a lossless **move**, a
deterministic **index**, and an optional lossy **summary**. The lossy part is added alongside; it only becomes a loss if
the raw exhaust is then discarded by disposition, and then only after it is verified present.

1. **Freeze.** The project is `finished`; no new claims.
2. **Index** (Gardener, deterministic, lossless): the manifest (SHA-256 per file, encoding), `provenance.jsonl` built from
   the events (what the project used, at what version, when, where; what it produced), `project.toml`, and the project's
   declared results files as they are.
3. **Write the bundle** to the store, and to offsite if policy says; encode losslessly while copying if the policy
   says (no in-place rewrite); verify every file by decode and hash. **Archiving is complete here.** The bundle is
   self-describing: it can be understood, and verified with coreutils, without Gardener. The bundle is an asset whose
   class is the highest class of what it holds.
4. **Narrative summary** (optional, per template): a **job**, run by the scheduler, reading the exhaust and writing a
   summary. Gardener requests it, registers the result as a derived asset with provenance (tool, model version, prompt
   hash) and a `lossy` flag on the edge, and adds it to the bundle's `summary/` folder. A failed or absent summary does
   not undo or block step 3.
5. **Propose retiring the working data**, by class and disposition:
   - refetchable inputs: retire (the store has them);
   - regenerable and original outputs: only after the bundle is verified with the copies policy requires;
   - exhaust with disposition `summarise`: only after the summary is registered and verified present;
   - exhaust with disposition `discard`: confirm.

## 8. Reclaim under pressure

A location has **watermarks** (policy numbers: high and low). A sweep that finds a location above its high watermark
produces **one ranked batch**: "location X at 91%: 7 proposals free up to 420 GiB, risk low", approvable as a batch or
per item. The default ranking is policy, not code:

1. a copy with a verified store copy and no live claim;
2. the exhaust of archived projects;
3. the working data of paused projects, once their bundle is verified;
4. never: an original with fewer copies than required, or anything under an active claim.

Two facts keep these numbers honest:

- **Physical against logical bytes.** A location is full in physical bytes; a copy's size is logical. With compression the
  two differ. Observations record both, and reclaim ranks by physical bytes freed.
- **Removing can free nothing.** On a location that keeps snapshots, deleting a file frees no space until the snapshot
  expires. So a proposal says "up to", and the sweep after each `retire` measures what was freed and records it as an
  event. A number checked afterwards can be trusted.

**Removal is two-stage** (from Rucio's design). `retire` earmarks the copy for removal at T; the bytes are removed at T if
the evidence still holds, and the mark can be lifted before then. The length of the window depends on whether the removal
is **recoverable**, not on which action it is: zero when another verified copy exists (the bytes can come back), and
longer when it is the last copy of something regenerable or the source of a lossy step. The lengths are policy, and an
earmarked copy frees no space until its window ends.

## 9. History

Answers are *where, which version, when, who*. They are not interpretation.

- `uses <project>`: assets@version with first and last claim time and where they were.
- `outputs <project>`: produced assets and their locations, archive included, and the project's declared results summary
  if it has one.
- `timeline <project>`: transitions and events.
- `used <asset@version>`: the projects that claimed it, and when.

Limit, stated so no one is misled: **history is only as good as the claims.** Work run by hand with no claim is recorded
as "last seen at", never "used". For a project to answer "what were the results", it must declare a results file as an
output.

## 10. Transformation

The owner named four: move, copy, lossless compression, lossy compression. None is a new action. The six actions of the
baseline stay; what changes is what a copy and a disposition can say.

| Named | In Gardener | Safety |
|---|---|---|
| **Move** (archiving) | `place` or the bundle write, then `verify`, then `retire`. Archiving also derives an index and an optional summary (section 7) | The gap between copy and removal is where checking and the person live; an atomic move removes it. A "move" may exist as a CLI macro, never as a primitive |
| **Copy** (to a backup, or to a node for use) | `place` to a cache; `protect` to a store or offsite | exists |
| **Lossless compression** | an *encoding* of a copy: same asset, same identity, different bytes. Test: decoding returns the exact original bytes | decode-and-hash before the raw bytes go |
| **Lossy compression** (summarise) | a *derived asset* made by a job, then `retire` of the source under disposition `summarise`; the edge is flagged `lossy`. Test: decoding does not return the original | never for an original; never automatic by default; the source is earmarked for removal for a recoverability window; provenance is never summarised |

Lossless compression has three cases, and only the first two are in scope early:

- **The host does it** (filesystem compression, block-level dedup): Gardener only observes it, for accounting.
- **While copying** (the bundle, a backup stream): done when data is moving anyway; verified by decode and hash.
- **In place**: later, off by default. It competes with the experiment for CPU and I/O, and a crash leaves a rewrite half done.

**Boundary.** Gardener runs only cheap, deterministic, byte-level transforms, at the location, at low priority. A
transform declares its properties (round-trips exactly or not; deterministic or not; needs a job or not). Summarisation
needs a model, is not deterministic, and is a **job** run by the scheduler. Gardener proposes it, registers the result
and retires the source. Otherwise Gardener allocates compute, which is the scheduler's.

## 11. The abstractions

Sketch, not a signature. Names are proposals.

```rust
// pure
fn plan(world: &World, policy: &PolicySet, now: Time) -> Plan;
fn reclaim(world: &World, policy: &PolicySet, now: Time, location: &LocationId) -> Vec<Proposal>;   // ranked

// capabilities, one per verb; a step receives only the ones its action needs
trait Observe   { async fn observe(&self, scope: &Scope) -> Result<Observation>;   // complete, or an error: never partial
                  async fn capacity(&self) -> Result<Capacity>;                    // physical and logical
                  async fn hash(&self, p: &Path, how: Hashing) -> Result<ContentHash>; }   // computed AT the location
trait Write     { async fn stage(&self, p: &Path) -> Result<Staged>;
                  async fn commit(&self, s: Staged, expect: ContentHash) -> Result<()>; }
trait Remove    { async fn remove_verified(&self, p: &Path, expect: ContentHash, guard: Guard) -> Result<Removed>; }

trait Transport { fn route(&self, from: &LocationId, to: &LocationId) -> Option<Route>;
                  async fn send(&self, r: &Route, src: &Path, dst: &Staged, p: &mut Progress) -> Result<()>; }
trait Transform { fn properties(&self) -> Props;                 // reversible, deterministic, needs_job
                  fn encode(&self, input: Reader, out: Writer) -> Result<EncodingTag>;
                  fn decode(&self, input: Reader, out: Writer) -> Result<()>; }
trait Kind      { fn recognise(&self, o: &Observation) -> Vec<Candidate>;
                  fn identity(&self, files: &Listing) -> ContentId;
                  fn guard(&self, c: &Copy) -> Guard; }
trait Source    { async fn open(&self, spec: &SourceSpec) -> Result<Reader>; }
trait Snapshot  { fn engine(&self) -> Engine;                     // runs AT the location, inside the probe
                  async fn snapshot(&self, db: &DatabaseRef, into: &Staged) -> Result<SnapshotMeta>;   // the engine's own backup facility
                  async fn check(&self, snapshot: &Path, against: Option<&DatabaseRef>) -> Result<DbChecks>; }   // integrity, row counts
trait Bundle    { fn write(&self, project: &Project, w: &dyn Write) -> Result<BundleRef>;   // index + contents
                  fn verify(&self, b: &BundleRef, o: &dyn Observe) -> Result<Verified>; }
trait Scheduler { async fn demands(&self) -> Result<Vec<Demand>>; }                // read side only
trait Notifier  { async fn propose(&self, p: &Proposal) -> Result<()>; async fn answers(&self) -> Result<Vec<Answer>>; }
trait Store     { /* the state: append-only where the model says so */ }
trait Clock     { fn now(&self) -> Time; }
```

- **`hash` runs at the location.** Reading terabytes over a link to hash them makes a sweep unusable.
- **`Guard`** is the memory of "names lie": the path is inside the managed root, is not a link, has no open file, was not
  written recently, and every file matches its manifest. `Remove` checks it itself, at the location.
- **`Kind` and `Source` are separate.** A lake asset has a kind and no source.
- **The scheduler's write side** (`prepare`, `release`, `where`) is the daemon's own API; core cannot name a scheduler.
- **The six actions** are small state machines built from `stage`, `send`, `verify`, `commit`, `remove_verified`. For
  every step the executor re-observes what the evidence depends on, stops and re-plans if it changed, acts, reads
  back, and records events. Steps are idempotent. A crash leaves a staged name, never a wrong answer.

## 12. Why this is not a reason to use Nomad, Rucio or Kubernetes

Full reasoning: `baseline.md` section 7 and `pocs/baby-rucio-poc-1.md`.

| Candidate | Overlap with Gardener | Verdict |
|---|---|---|
| **Nomad** | None for seven of the nine original concepts. Partial for location (node, host volume) and claim (an allocation holding a volume) | Stays the scheduler. Three seams: its job list becomes claims; `where(asset)` advises its volume constraints; its event stream is an input |
| **Rucio** | Strong on most concepts: replica, rule with lifetime and locks, tombstone then reaper, auditor over dumps, approval | **Build small on its concepts** (provisional, POC 1). It delegates transfer to FTS or Globus, has no confirm step or dry run before deletion, checksums are not SHA-256, no pull from a publisher or registry, and costs more to run than one person's lab should carry |
| **Kubernetes caches** (KServe's local model cache, Fluid) | `place` only | Need Kubernetes; prior art, not candidates |

Borrowed from Rucio: the state separate from storage, an owner with a budget, a time-limited claim, two-stage
removal, space pressure and least-recently-used order as signals, quarantine before deleting what the state does not know,
approval at the moment of commitment. Not borrowed: delegated transfer, a multi-organisation identity model, grid scale,
a fleet of daemons coordinating through a database.

## 13. Workspace

| Crate | Contents | Depends on |
|---|---|---|
| `gardener-core` | the data, the world, the plan function, reclaim, the executor, the traits, an in-memory `Store` and `Clock` | nothing outside |
| `gardener-project` | the lifecycle state machine, templates, budgets, attribution, dispositions | core |
| `gardener-history` | the read model and its queries | core |
| `gardener-bundle` | the archive format and its verifier, readable without Gardener | core |
| `gardener-config` | site configuration schema, validation, `check-config` | core |
| `gardener-store-sqlite` | the state file | core |
| `gardener-probe-proto`, `gardener-probe` | the framed protocol and the transient helper (section 14) | proto |
| `gardener-location-local`, `gardener-location-ssh` | a local directory, and any location over ssh via the probe | core, proto |
| `gardener-transport-*` | one per way of moving bytes | core |
| `gardener-transform-*` | lossless encoders, one per codec | core |
| `gardener-kind-model`, later `-dataset`, `-image`, `-lake` | one per kind | core |
| `gardener-kind-database` | the `database-snapshot` kind and the database concept's rules | core |
| `gardener-engine-sqlite` | the `Snapshot` implementation for SQLite, compiled into the probe | core, proto |
| `gardener-source-*` | a publisher, a container registry, a local folder | core |
| `gardener-sched-nomad` | reads the job list for demands; the prestart client | core |
| `gardener-notify-*` | the first is the daemon's own inbox | core |
| `gardener-testkit` | the simulated fleet, fault injection, contract suites, generators (section 16) | core |
| `gardener` | daemon, CLI, HTTP API: composition only | everything above |

A CI test fails if `gardener-core`'s dependency tree contains an adapter, a scheduler client, an HTTP client or an ssh
library.

## 14. Observing and moving without an agent

No resident agent, but a transient helper. The daemon pipes the `gardener-probe` binary to a location over the access
the daemon's host already has, runs it from a temporary folder, reads framed output, and leaves nothing running.

- A static helper per platform does not depend on what is installed; the locations differ (Linux servers, arm64
  appliances, a Mac, a storage appliance with no home folder).
- Sampled signatures, full hashes, free space (physical and logical) and the open-file check are cheap where the bytes
  are.
- The probe also recognises a database by its file header, observes whether a process has it open for writing, reports
  the filesystem's type (a network filesystem is a fact the admission rule needs), and, for a database, carries the
  engine (SQLite's own library) so that a snapshot is taken at the location by the engine's backup facility.
- **Framing defeats lost exit codes and truncated output.** The output ends in a trailer with a count and a checksum;
  without a matching trailer the observation is an error and the copies are `stale`. Exit status is never consulted.
- Read-only unless started with the write flag, which the ssh adapter passes only to a step holding `Write` or `Remove`.
- Nothing installed, no sudo. A location that cannot run a binary falls back to a fixed set of read-only commands, with
  the same framing rule; build that only if a real location needs it.
- Reading back a file just written can be answered by the page cache; `verify` after a write bypasses or drops the
  cache where the platform allows, and the sweep re-verifies on a schedule.

Cost: probes for each platform must be built in CI, and the daemon's host may have no toolchain. They are released as
artifacts and checked by hash before each use.

## 15. Process model

- **One daemon** per site, one state file, one writer. The CLI is a client except for commands that need no daemon
  (`check-config`, `plan` against a state file, `sim`).
- **The daemon runs outside the scheduler.** The scheduler will depend on Gardener to prepare assets; a Gardener that is a
  scheduler job needs the scheduler to start it. It runs as a service unit on the controller. A scheduler's job also
  cannot see the controller's login keys, and Gardener uses the host's access and holds no secrets.
- **`prepare` has a fast path.** If every asset is verified at the location and was observed recently enough (policy), the
  answer is paths with no I/O. Otherwise `place` starts and `prepare` answers "not yet", with the reason, the progress
  and an estimate from measured link speeds. If this is slower than fetching by hand, Gardener records a fiction.
- **Concurrency is data:** one writer per location, a cap on parallel streams per route, a cap on bytes removed per run.
- **Events are the interface:** the notifier, the report, the metrics and the history are views over the event log.
- **The state file is an original.** It is protected like one.

## 16. How it is tested

The goal is that no safety property depends on someone remembering it. Cheapest layer first.

| Layer | What it proves | Cannot prove |
|---|---|---|
| 1. Plan and reclaim properties | Over generated worlds: no `retire` without a verified other copy; planning twice gives one plan; an unobserved location yields no conclusion; no original ends under-copied without a proposal; no step lacks a reason; **no reclaim proposal touches an active claim or an under-copied original**; **no lossy step for an original, or before the summary is verified registered** | that the world was observed truthfully |
| 2. Simulated fleet with faults | The executor and the safety protocol against in-memory locations that can: be unreachable, report success for everything, truncate output, flip a bit, fill up, change between plan and run, carry a name that lies, drop a transfer halfway, **keep snapshots so a removal frees nothing**, **crash mid-encode**, **a database written while it is snapshotted**, **a database offered a location on a network filesystem** | real disks, ssh, clocks |
| 3. Adapter contract suites | One suite, run against every `Observe`, `Write`, `Remove`, `Transport` and `Transform` implementation. **Lossless: `decode(encode(x)) == x`; a corrupt encoding is detected.** **Snapshot: a restored snapshot passes the engine's integrity check and its row counts match the source** | platforms the suite is not run on |
| 4. Real transport in a container | The ssh adapter and the probe over a real `sshd`, with the layer-2 faults applied for real | the first site's own hosts |
| 5. Scenario tests on an invented network | The lifecycle end to end: a project is declared, provisioned, paused, finished, archived, restored. **An archive round trip: archive, destroy the working data, restore, byte-identical.** **A fleet filled past its watermark yields a ranked batch.** **Every produced asset has a recorded producer or is explicitly unattributed.** **A bundle verifies with coreutils alone.** **A database's lifecycle: a final snapshot is only proposed with the writer stopped, and the live database is earmarked only after the bundle verifies** | policy numbers a real site would choose |
| 6. Site rehearsal | The site's real configuration against a simulated fleet built from a real observation, so the site sees what its policy would do before a byte moves | that the network matches tomorrow |
| 7. Canary | A small synthetic asset in a scratch area of each location, taken through the whole chain on every sweep; if it fails, nothing else runs | nothing: it checks the other six |

Rules:
- Every incident becomes a named test: a store holding a folder without a manifest; a machine whose `ssh` loses exit
  codes; a folder that looks finished and is a live pack; the same name with different content; a copy in progress when
  the sweep read it; a removal that freed nothing.
- Test data is invented. Real observations stay in the site's repository, used only by layer 6 there.
- Time is injected; there is no `sleep` in a test.
- The `prepare` fast path has a latency budget test against the simulated fleet, whose number comes from the first site's
  measurement of hand-fetching.
- A defect found anywhere gets a test in the lowest layer that can reproduce it, before the fix.

## 17. Replacing a site's scripts

A site's scripts fall into four groups. Sorting them honestly is the first migration job; most will be in group 4.

| Group | Example from the first site | Becomes |
|---|---|---|
| 1. Moves or removes asset bytes | a script that adds to the store, copies to nodes and removes node copies; one that deletes named folders from a node | the actions; the script becomes a thin shim over the CLI, then goes |
| 2. Observes assets or projects | a read-only census across machines; a project census | the sweep and the report, after a parity period |
| 3. Stages a job's inputs | a prestart step that copies inputs from a share to local disk | `prepare` as the same prestart task |
| 4. Anything else: host maintenance, backups, monitoring, installs | storage-appliance scrub and snapshot scripts, node installers | not Gardener's; they stay in the site's repository |

Per action, not per script:

1. **One owner per action at any time.** A site's configuration has a `mode` per action: `off`, `shadow`, `propose`,
   `apply`.
2. **Shadow, then propose, then apply.** In `shadow`, Gardener records what it would do and the site compares it with
   what the script did; every difference is a defect in one of them.
3. **Read what exists, do not reorganise it.** The store's existing layout and manifests are read as they are; `adopt`
   brings an existing store into the state without moving a file. Existing projects are adopted by proposal from
   observation (rule 8), never by asking for a declaration first.
4. **Shim the old command line** so people and agents that know it are not broken. When nobody has called a shim for an
   agreed period, it goes.
5. **Parity before deletion.** A script is deleted only after its replacement has run in `propose` through real cases,
   the site's rehearsal passes, and its tests have been ported to the nearest layer here.
6. **Rollback is a mode change.** Gardener's writes only add until removals are enabled, and removals wait for a person.
7. **After removals are enabled, anything else that moves assets is a defect** (baseline section 11). The site enforces it
   by deleting the old ways.

Data at risk now does not wait: originals that exist on one machine are protected by the site's existing means the day
they are found, not the day `protect` ships.

## 18. Stories: dependencies, not an order

The order of work comes from story creation in Ceetrix, from the dependencies below and the owner's priorities. This
section lists the themes and what each needs, so that the stories can be cut without losing a requirement.

| Theme | Delivers | Needs |
|---|---|---|
| Foundations | workspace, CI, the dependency-rule test, the testkit skeleton, core data, the configuration schema and `check-config`, the example network | nothing |
| Observe and attribute | local and ssh locations, the probe, the model kind reading the existing manifests, the sweep, the report (**including the unattributed total and physical against logical bytes**), metrics, the state file, proposed projects | Foundations |
| Protect | `Write`, the staged-commit protocol, `Transport` (relay), `adopt`, class declaration, `protect`, first-run-is-confirm, the inbox notifier, approvals bound to evidence | Observe and attribute |
| Reclaim and archive | `Remove` and `Guard`, `retire` with its recoverability window, watermarks and ranked batches, the freed-space check, the bundle and its verifier, `finished to archived` | Protect |
| Provision and prepare | the publisher source, `fetch`, `place`, scheduled re-verify, claims and expiry, `prepare` and `release` with the fast path, the daemon API and CLI client, the scheduler adapter, direct transport | Protect |
| History | the read model and its queries | Observe and attribute for what has been seen; Provision and prepare for "used" to be trustworthy |
| Transforms | encodings while copying, then the `summarise` disposition and the summary job request | Reclaim and archive |
| Databases | the database concept, the `database-snapshot` kind, snapshots through the engine's backup facility, `protect` and `place` for databases, writer-stopped proposals, the network-filesystem refusal | Protect (snapshots are assets, so copying, verifying and placing are Protect's) |
| More kinds | dataset, image, lake asset, one each | Protect |

Transforms in place (rewriting a copy where it sits) are not a theme: they are built only if a site asks.

## 19. Databases

Definition and the six differences from an asset: `baseline.md` section 2, Databases. This section is how they are
handled. SQLite is the first engine because the first site has several; others are later `Snapshot` implementations.

| Step | What happens |
|---|---|
| **Observe** | The probe recognises a database by its file header, reports whether a process holds it open for writing, and reports the location's filesystem type. A database is `tracked` once it belongs to a project; until then it is `unattributed`, like any bytes |
| **Admit** | A location on a network filesystem is refused for a database. The refusal is an admission rule over an observed fact, so it holds even if configuration is wrong |
| **Snapshot** | `Snapshot::snapshot` runs at the location, inside the probe, through the engine's own backup facility, into a staged name. It is the only way Gardener copies a database. The result is a `database-snapshot` asset related to the database by `snapshot-of`, with its content hash |
| **Verify** | The engine's integrity check, row counts equal to the source's at the instant of the snapshot, and the content hash, all after the snapshot has been read back at its destination |
| **Place and protect** | A snapshot is placed and protected like any asset. How often snapshots are taken, how many are kept and where are policy |
| **Restore** | `place` of a database at another location restores a snapshot there and verifies it. It never moves live files |
| **Archive or move** | The final snapshot needs the writer stopped. Gardener **proposes** the stop, with the evidence (who holds the file open), and a person or the scheduler does it. The live database is earmarked only after the bundle has verified, and only on `confirm` |

**Class.** By cost of loss, like anything else. A database a job can rebuild from other assets is `regenerable` and has a
`derived-from` relation to them (and `requires` to the code that rebuilds it). A database that holds the only copy of
something is an `original`, and its snapshots must satisfy the copies policy requires.

**Direction of truth.** For an asset the store is authoritative and caches are copies. Here the live database is
authoritative and snapshots in a store are the copies. Reclaim therefore never treats the live database as a cache copy,
and never earmarks a snapshot that is the last one of a state policy requires.

Worked example, generic: an analytics database written by a collector's ingest from a lake. It is a database, in a
project, class `regenerable` (it can be rebuilt from the lake, an `original`, at a cost), on a local filesystem. Protection:
snapshots to a location with enough durability, a count that is the site's policy. At the project's end: a proposal to
stop the collector, a final snapshot, the bundle, and only then an earmark on the live file.

Not covered: lakes and bare git repositories share the shape (live, one writer, a consistent snapshot needed). Whether
they share this concept is open (`baseline.md` section 10).

## 20. Open questions and numbers

Questions:

- **Job outputs.** A job's save step (results back to a share): a produced asset (Gardener's, with a project) or a file a
  job owns? With projects, the answer is probably "produced asset"; confirm with the site.
- **Where the probe is built and trusted:** CI artifacts pinned by hash in the site's configuration. Who signs them?
- **Reading a store's existing layout:** configuration of the model kind, or a second kind?
- **Which platforms the probe must run on:** a fact about the first site, to be asked of the session that looks after it.
- **What a person sees and how they answer:** the channel, and what makes a proposal decidable in one reading.
- **How a job file declares assets and its project** so that it stays readable and portable.
- **Relations in retirement:** may a base model go while its fine-tune stays?
- **Databases:** whether lakes and bare git repositories share the concept; how the engine of a database is told apart
  beyond the file header (SQLite first); and how snapshot cadence is expressed in policy.
- The rest of `baseline.md` section 10 stands.

Numbers this design needs and does not invent. They are site policy, supplied by the owner or the session that looks
after the site, and some need real data: the watermarks per location; each project's budget; the idle period before a
pause is proposed; the recoverability windows; how much summarised text counts as an acceptable replacement for logs (needs a sample of
real logs); the number of sweeps that counts as parity; the period before a shim is deleted; the `prepare` latency
budget.
