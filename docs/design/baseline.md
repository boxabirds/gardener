# Gardener: baseline design

Status: baseline, written before any code. It fixes the vocabulary and the boundaries. Everything marked **[open]** is a
question for the people building it, not a decision. Amended 11 Dec 2026 (owner approved): a tenth word, **project**;
three classes by cost of loss; durable history; encodings and earmarked copies; reclaim under pressure; the order of work
moved to story creation. Amended 12 Dec 2026 (owner approved): an eleventh word, **database**; "catalogue" replaced by
"state"; a glossary of terms that are not concepts. `architecture.md` is the proposal for how it is built.

## 1. What Gardener is for

**Responsibility, in one sentence: make sure the right assets are in the right place for jobs, and nowhere else for
longer than they are needed.**

A network that runs AI workloads accumulates large files that are expensive to move and easy to forget: model weights,
datasets, container images, benchmark records. Without something whose job it is, three things happen. They were all
observed on the first site (section 9):

- Assets are fetched straight onto whichever machine needs them, so no place holds a complete, verified set.
- Copies stay where they were last used. Disks fill with assets that nothing has opened in weeks.
- Assets that were expensive to create and exist nowhere else sit beside ones that can be fetched again, with nothing
  telling them apart.

A fourth thing follows from the first three. Nothing links a byte to the work that made or uses it, so no byte can be
removed safely, and none can be traced afterwards: which version of a model a piece of work used, or where its results
went. The unit that owns bytes, pauses, finishes and is archived is a **project** (section 2).

Gardener replaces ad-hoc scripts and surveys with **well-defined structures and events**. It is not full automation:
obvious steps are done by a regular sweep, and steps that destroy or commit something wait for a person to confirm.
The problems it is built against are listed in `architecture.md` section 1; every feature is checked against them.

## 2. Concepts

These eleven words are the whole model. Code, configuration, the API and the documentation use them and no synonyms.

| Concept | Meaning |
|---|---|
| **Asset** | A named, versioned, immutable thing with a content identity: `kind`, `name@version`, size, checksums, provenance. A changed asset is a new version, never an overwrite |
| **Kind** | A type of asset: model, dataset, container image, lake asset, database snapshot, and others later. A kind defines how identity is computed, how an asset is fetched and verified, and how a copy is recognised at a location |
| **Class** | What losing an asset would cost. `refetchable`: it came from a public source and its provenance says where. `regenerable`: it was made here and can be made again at a cost (finished media, intermediate checkpoints). `original`: it was made here and cannot be made again. Class drives protection, never convenience |
| **Location** | A place that can hold copies, with a role: `store` (authoritative and durable), `cache` (a working copy next to compute), `registry`, `offsite`. A location has capacity (physical and logical bytes), watermarks, a reachability, and transfer rules (for example: one writer at a time) |
| **Copy** | One asset at one location and path, as last observed: first seen, last verified, last written, last read, its encoding, and whether it is earmarked for removal |
| **Claim** | A statement that a consumer needs an asset at a location, from a time until a time or until a job ends. A claim always expires and always belongs to a project. Claims come from a scheduler's jobs, from a person, or from a schedule |
| **Relation** | An edge between assets: `derived-from` (a fine-tune, a quantised copy or a summary and its source; an edge is flagged `lossy` when the source cannot be recovered from the result), `requires` (a pack and its draft model, an image and its base), `part-of` (a shard and its dataset), `uses` and `produced` (a project and an asset, with times), `snapshot-of` (a database snapshot and its database) |
| **Policy** | A declarative rule over kinds, classes and location roles. Examples: an original has a verified copy in a store and one offsite; a cache copy with no claim and no read for N days is proposed for retirement; nothing is ever deleted from a store |
| **Event** | One thing that happened, or was proposed or decided: observed, proposed, approved, done, failed. It records when, who or what acted, on which asset, copy or project, and the evidence. An event is never edited or deleted. Events are the audit trail, the interface for notifications, and the source of history |
| **Project** | The holder of claims and the owner of produced assets: a piece of work that has a beginning, may pause, and ends. A project has a state (`declared`, `active`, `paused`, `finished`, `archived`), a workspace (a location and a budget), and a template: what it needs, what it produces, and a disposition for each kind of output. Bytes that belong to no adopted project belong to the built-in `unattributed` project. A project is first **proposed from observation** and confirmed by a person; nobody is asked to declare one in advance |
| **Database** | Live data that changes in place and has a writer Gardener does not control: a SQLite file with its write-ahead log, and other engines later. It is **not an asset**: an asset is immutable and identified by its content, and a database is neither. What Gardener keeps, verifies, places and archives are its **snapshots**, which are assets of kind `database-snapshot` related to the database by `snapshot-of`. A database belongs to a project, has a class like anything else, and its live instance is authoritative: its snapshots are the copies (`Databases`, below) |

Three derived words:

- **Action**: a change Gardener can make, planned from the difference between what policy and claims want and what the
  copies show. The set is small: `fetch` (from the source into a store), `place` (store to cache; for a database, a snapshot restored at the
  destination), `verify`, `adopt` (a copy found outside the system is given an identity and a store copy), `protect` (an
  original gains the copies policy requires; for a database, by taking snapshots), `retire` (a copy is earmarked for removal, and removed when its window ends, once another verified copy
  exists or a person has confirmed). Every action is idempotent, checks its preconditions when it runs and not only when
  it was planned, and records events. Larger operations are compositions of these, never new primitives: *move* is
  `place`, `verify`, `retire`; *archive* is the project's bundle written and verified, then `retire` of its working data
  (`architecture.md` section 7).
- **Approval level**: per policy, an action is `automatic`, `announce` (done after a stated delay unless someone
  objects) or `confirm` (waits for a person). The default for anything that removes bytes is `confirm`. The first time
  an action, or the first removal of a kind, runs at a site it is `confirm` whatever the policy says.
- **Disposition**: what a project wants done with a kind of output when it ends: `keep`, `archive`, `summarise` or
  `discard`. `summarise` makes a derived asset, flagged `lossy`, and only then may the source be retired.

### Encodings

A copy has an **encoding**: how its bytes on disk relate to the asset's content. `raw`, or a lossless compression. The
test is one question: does decoding return the exact original bytes? If yes, the encoding is lossless and the asset is
unchanged. If no, it is a different asset (a derived one), and its relation to the source is flagged `lossy`. Lossless
encoding is done by the host, or while a copy is being made, and verified by decoding and hashing. Lossy derivation
needs a job and is never done for an original.

Two rules follow, and they decide what may be summarised: **structured records are lossless forever** (provenance,
manifests, events, declared results), and **only unstructured exhaust may be lossy**.

### Databases

A database differs from an asset in six ways, each seen at the first site:

1. **It changes in place.** An asset never does. A database is written continuously by a service.
2. **Its writer is outside Gardener's control.** Gardener can observe, and can propose that the writer be stopped; it
   never stops one.
3. **It cannot be copied as files.** The data file and its write-ahead log are one state, so a file copy of a live
   database can be torn. A copy is made with the engine's own backup facility.
4. **It has placement limits.** Some engines cannot run on a network filesystem. A location whose filesystem is a network
   filesystem (an observed fact, not a declaration) is refused for a database.
5. **Verification differs.** A snapshot is checked by the engine's integrity check and by row counts against the
   source, as well as by its content hash.
6. **The direction of truth is reversed.** For an asset the store is authoritative and caches are copies. For a
   database the live instance is authoritative and the snapshots in a store are the copies.

Rules that follow:

- Gardener never moves a live database, and never copies its files directly.
- `protect` for a database takes **snapshots** through the engine's backup facility and places them like any asset.
  `place` of a database at another location is a snapshot restored there.
- Archiving or moving a live database needs its writer stopped for the final snapshot. Gardener **proposes** this, and a
  person or the scheduler does it.
- Class is by cost of loss like anything else: a database that can be rebuilt from other assets by a job is
  `regenerable`, with a `derived-from` relation to its sources.

Whether lakes and bare git repositories (also live, with one writer) share this concept is open (section 10).

### Terms used here that are not concepts

These add no concept; they are defined so that each is used one way.

- **Provenance**: for an asset, where it came from; for a project, which assets it used and produced, and when.
- **Exhaust**: the unstructured output of a project that is not a declared result: logs, intermediate files, scratch.
  Only exhaust may be lossy.
- **Summary**: a derived asset that stands for a source in less space, made by a job. Its relation to the source is
  flagged `lossy`.
- **Bundle**: the self-describing record of a finished project, written to a store: a manifest of every file with its
  checksum and encoding, the project's provenance, its declared results, and optionally a summary. It can be read and
  verified without Gardener.
- **History**: what can be asked of events and relations: which assets a project used and when, what it produced and
  where it is now, and a timeline of its transitions. Answers are where, which version, when and who; never what a
  result means.
- **Workspace**: the location, with a path, where a project's working data lives while it is active or paused.
- **Budget**: the physical space a project may hold in its workspace. A number, and the site's policy.
- **Watermark**: a free-space level of a location, high or low. Crossing the high one starts reclaim; reclaim stops at
  the low one. Numbers, and the site's policy.
- **Reachability**: whether a location can be observed now. "Online" and "offline" mean this and nothing else (a
  sleeping laptop is offline). They are never used for whether data can be used in place or must be staged first, and
  the model uses no temperature words (hot, cold) for that either: the `store` and `cache` roles carry it.

### States a copy can be in

These are queries over the model, not stored flags, so they cannot drift:

| State | Definition |
|---|---|
| tracked | the copy matches a known asset |
| untracked | bytes at a location that match no known asset |
| claimed | a live claim names this asset at this location |
| idle | tracked, unclaimed, and not read within the policy's period |
| unprotected | an original with fewer verified copies, or in fewer roles, than policy requires |
| stale | not observed by the last sweep that should have seen it |
| earmarked | chosen for removal; its bytes are still there until its window ends, and the earmark can be lifted before then |
| unattributed | tracked or untracked bytes that belong to no adopted project |

## 3. The three loops

**Sweep (regular).** Observe every location; record copies; evaluate policy against copies and claims; emit events;
plan actions; run the automatic ones; announce or ask for the rest. A sweep that cannot reach a location marks its
copies stale. It never concludes that something is gone or safe from silence.

**Prepare (on demand).** A consumer, normally a scheduler on behalf of a job, asks: *these assets, at this location*.
Gardener creates a claim, places whatever is missing, verifies, and answers with paths, or with "not yet" and a reason.
When the job ends the claim is released. This is the only way compute and assets meet.

**Reclaim (under pressure).** A sweep that finds a location above its high watermark produces one ranked batch of
proposals ("this location is at 91%; seven proposals free up to 420 GiB, risk low"). Order is policy. The default:
copies that have another verified copy and no live claim; then the exhaust of archived projects; then the working data
of paused projects once their bundle is verified. Never an original with fewer copies than required, and never anything
under an active claim. Two facts keep the numbers honest: a location is full in physical bytes, not logical ones; and on
a location that keeps snapshots a removal can free nothing, so a proposal says "up to" and the sweep after each
removal records what was actually freed.

**Project lifecycle.** A project moves `declared`, `active`, `paused`, `finished`, `archived`, and back to `active` by a
person. Each transition is an action with an approval level (`architecture.md` section 6). Pausing releases caching
claims and protects originals; archiving writes a self-describing bundle (a manifest, the provenance, the declared
results, and optionally a summary) to a store, and only then proposes retiring the working data.

```
            claims                    observations
 scheduler ────────►  ┌───────────┐ ◄──────────── locations
 person    ────────►  │  Gardener │
 schedule  ────────►  │  state +  │ ──► actions (fetch, place, verify, adopt, protect, retire)
                      │  policy   │ ──► events  ──► notifier ──► person (confirm / object)
                      └───────────┘
```

## 4. Structure of the software

One Rust workspace. The names are proposals **[open]**.

| Part | Contents | Knows about |
|---|---|---|
| `gardener-core` (library) | The model in section 2, the state store, policy evaluation, the planner, the events | Nothing outside itself: no scheduler, no transport, no site |
| Adapters (traits in core, implementations in their own crates) | `Inventory` (observe a location), `Transport` (move bytes between two locations), `Scheduler` (turn jobs into claims; how a job asks for `prepare`), `Notifier` (put a proposal in front of a person and take the answer), `Kind` (per asset type) | One outside system each |
| `gardener` (daemon, HTTP API, CLI) | Runs sweeps on a schedule, serves `prepare` and `release`, serves the state for reading, takes confirmations | Core and the adapters the site's configuration enables |
| Site configuration | Locations and their roles, kinds in use, policies and their numbers, which adapters and how to reach things | One network. **It does not live in this repository** |

State is one SQLite file on the machine that runs the daemon: tables `asset`, `location`, `copy`, `claim`, `relation`,
`event`, `action`, `project`, `database`. The `copy` table is rebuilt from observation; nobody types into it. A lost state file
costs the next sweep nothing it cannot rebuild, since stores hold their own manifests, but it costs **history**, and
history is a purpose of this system, not a by-product: which version a project used, and where its results went. So the
state file is itself treated as an original and protected as one, and each project's provenance is also written into
its archive bundle, which can be read without Gardener.

Design rules that follow from the first site's failures:

1. **Observation over declaration.** Whatever can be read from a location is read, on a schedule. People are asked only
   for what cannot be observed: that an asset is an original, and that an unread copy should stay.
2. **Identity is content.** A folder name is a hint. **[open]**: full hashing of terabytes on every sweep is too slow;
   the working assumption is a manifest written when an asset enters a store, and size plus sampled content for
   recognising copies elsewhere, with full verification before any removal.
3. **"Last read" is weak evidence.** Many filesystems do not record reads faithfully. Idleness proposes; it never
   decides. A claim is the strong signal.
4. **Removal is the last step of a verified chain,** never a first step: a store copy is read back and matches before a
   cache copy goes.
5. **Gardener holds no secrets** and stores no credentials. It uses the access the host running it already has.
6. **No numbers in code.** Periods, thresholds, watermarks, budgets and copy counts are policy, set in the site's
   configuration.
7. **The state is separate from the bytes and outlives them.** Removing bytes never removes the record of them: a
   retired copy and an archived project stay in the state for good.
8. **Removal is two-stage.** A copy is earmarked first and removed when its window ends, if the evidence still holds.
   The window depends on whether the removal is recoverable (another verified copy exists), not on which action it is:
   none when it is, longer when it is the last copy of something regenerable or the source of a lossy step.
9. **Structured records are lossless forever; only unstructured exhaust may be lossy.** A summary that drops the fact a
   later question needs is the failure to design against.
10. **Observation over declaration applies to projects too.** They are proposed from what is seen and confirmed by a
    person.

## 5. Kinds, first cut

| Kind | Identity | Fetch | Notes |
|---|---|---|---|
| model | publisher, repository, revision; per-file checksums in a manifest | from the publisher into a store, once | derived assets (quantised copies, adapters, merges) are separate assets with a `derived-from` relation; a fine-tune made on site is an original |
| dataset | name and version; manifest | from its source, or registered as an original | `part-of` for shards |
| container image | registry, repository, digest | from a registry | a registry is a location role; nodes' image caches are caches. Images built on site are originals unless their build is reproducible from a pinned source **[open]** |
| lake asset | defined by the lake's own record format | never fetched: produced by jobs | append-only and usually single-writer. Gardener observes and protects; it does not move or retire these without a kind-specific policy **[open]** |
| database snapshot | the content hash of the snapshot file, plus the engine's integrity check and row counts | never fetched: produced by `protect` from a database, through the engine's backup facility | `snapshot-of` its database. Immutable like any asset; the database it came from is not an asset (section 2, Databases) |

A new kind is a new implementation of the `Kind` trait and nothing else.

## 6. How a scheduler uses it

The scheduler remains the only thing that allocates compute. Gardener is the only thing that moves or removes assets.
Neither does the other's work.

- A job declares the assets it needs by identity, not by path, and the project it belongs to. A job that names no
  project is attributed to `unattributed` and said so.
- Before the job's main task starts, a preparation step calls `prepare` and blocks until the assets are in place, or
  fails with Gardener's reason. With Nomad this is a task that runs before the main task in the same allocation; the
  exact mechanism is to be verified against the Nomad version in use **[open]**.
- The job's end releases its claims. A job that dies without releasing is covered by claim expiry.
- Gardener may read the scheduler's job list to create and release claims itself, so that jobs written before Gardener
  existed are still seen.

Gardener never decides which machine runs a job. If a scheduler asks which locations already hold an asset, Gardener
answers; using the answer is the scheduler's business.

## 7. Why this is not a reason to adopt Kubernetes

The question is fair: a daemon that reconciles desired and observed state, with adapters and policies, looks like the
start of a platform. It is not one, for these reasons.

- **Kubernetes does not solve this problem.** It schedules containers and attaches volumes. It does not decide which
  of several multi-gigabyte assets should be cached beside which machine, when a cached copy should go, or that an
  irreplaceable asset has too few copies. Its one built-in lifecycle for large local files is image garbage collection
  under disk pressure, which is the opposite of a policy. A site on Kubernetes would still have to build Gardener, as
  an operator.
- **The fleets this is for are not a cluster.** The first site has machines of four kinds: Linux servers with GPUs,
  arm64 appliances, a laptop that sleeps, and Macs whose GPU work does not run in containers. It also has a storage
  appliance that is not a compute node at all. A scheduler that can start plain processes as well as containers fits
  such a fleet; a platform that assumes every workload is a container on a Linux node does not.
- **The cost lands on one person.** A control plane, its upgrades, its networking and its storage layer are work that
  buys nothing here that the existing scheduler does not already give.

So the design keeps the orchestrator behind the `Scheduler` trait, and Gardener is an application that can be hosted
three ways:

| Host | Shape |
|---|---|
| Nomad | the daemon as a service job or a system unit; `prepare` as a pre-start task; claims read from the job list |
| Kubernetes | the same core as an operator; `prepare` as an init container or a volume driver; claims from pod specifications |
| Standalone | the daemon and the CLI with no scheduler: a person or a script calls `prepare` and `release`. A separate layer, `gardener-standalone`, can be added later for sites with no scheduler; it is not part of the first work |

Nothing in `gardener-core` may assume which of the three it is running under. That is the test of the boundary.

## 8. Order of work

**The order is set in story creation, in Ceetrix.** This section fixes only what cannot be reordered, because each is a
safety dependency. The themes and what each needs are in `architecture.md` section 18.

- **Nothing writes before it can observe.** The model, the configuration format, the state store and an observe-only
  sweep (the states in section 2 as queries, a readable report including the unattributed total, metrics) come first.
  No action changes anything until they exist. This alone replaces the manual survey in section 9.
- **Nothing removes before the chain it depends on exists.** `retire` needs `verify`, an approval path and a way to
  read back another copy. First actions that write only add copies (`protect`, `place`); the first that remove bytes come
  after them.
- **Jobs depend on Gardener only after what they depend on is safe.** `prepare` and claims bind a scheduler to Gardener,
  so they come after the actions they rely on (`fetch`, `place`, `verify`) can be trusted.
- **History is only as good as its claims.** It can be asked of what has been recorded from the first sweep, but it is
  trustworthy for "used" only once jobs go through `prepare`.

Each step is useful if the next is never built.

## 9. What the first site showed

One read-only survey of a seven-machine site and its store, taken while this was written. Numbers are rounded; machine
names and paths are deliberately absent, as everywhere in this repository.

- The store held 13 models, about 200 GiB. The machines held more than 1.8 TiB of models in the agreed folder and over
  1.3 TiB more in tool caches, per-install folders and project directories.
- On four of seven machines most model files had never been through the store.
- The store's folder for originals was empty, while fine-tunes, merges and training checkpoints made on site existed
  only on the machines that made them, some newer than the last backup of those machines.
- The same sets of image and video models, finished with weeks earlier, sat on three machines at once.
- A written policy existed and was sound. Nothing checked it, and following it had been slower than ignoring it.

## 10. Open questions

- Agentless observation over the access the daemon's host already has, or a small agent on each location? The first
  site suggests agentless first.
- What a person sees and how they answer: which channel, what a proposal must contain to be decidable in one reading.
- How claims are expressed in a job file so that a job stays readable and portable between sites.
- Whether an asset's class can ever be inferred, or must always be stated when it first appears.
- How relations change retirement: may a base model go while its fine-tune stays?
- What makes a proposed project good enough to confirm in one reading: which observations (folder layout, job names,
  claims) group bytes into a project, and how wrong guesses are undone.
- A job's save step (results back to a share): a produced asset belonging to a project, or a file the job owns?
- Which dispositions beyond `keep`, `archive`, `summarise` and `discard` a site will need.
- Do lakes and bare git repositories share the concept of a database (live, one writer, a consistent snapshot needed), or
  stay kinds of their own? Decide when the lake kind is designed, not before.
- Several sites, or one site with a slow link to an offsite location: out of scope until one site works.

## 11. Separation of concerns

The rule: **this repository works in concepts. A real network is one configuration of them, kept elsewhere.**

| Concern | Belongs to | Not to |
|---|---|---|
| What an asset, copy, claim, policy and event are; planning and running actions | Gardener (`gardener-core`) | any site, any scheduler |
| Which machine runs a job, priorities, eviction, GPUs | the scheduler | Gardener. It never allocates compute and never needs to know what a GPU is |
| Moving, verifying, placing and removing asset bytes | Gardener | the scheduler, job scripts, people with `rsync`. Once `prepare` is in service, anything else that moves assets is a defect to report |
| Which locations exist, their roles, addresses, paths, capacities; policy numbers; which adapters | the site's configuration, in the site's own private repository | this repository. No machine name, address, user path, account or token appears here, in code, tests, documents, examples or commit messages |
| Credentials | the host Gardener runs on (its existing logins and keys) | Gardener's state or configuration. It stores no secret |
| Alerting | the site's monitoring, fed by the metrics and events Gardener exposes | Gardener. It notifies about its own proposals; it is not a monitoring system |
| What a model is good for, benchmarks, which engine reads which file format | whoever runs those workloads | Gardener. A model is bytes with an identity and relations |
| Backups as a whole | the site | Gardener, except the one promise that an original has the copies its policy requires |

### The contract with a scheduler

Small on purpose, so that Nomad, Kubernetes or nothing at all can sit on the other side:

- `prepare(project, assets, location, until)` gives paths, or "not yet" with a reason. It creates a claim. A call that
  names no project is attributed to `unattributed` and said so.
- `release(claim)`. Claims also expire by themselves.
- `where(asset)` gives the locations that hold a verified copy. Advice only.
- Optionally, Gardener reads the scheduler's job list to make and release claims for jobs that do not call it.

Nothing in `gardener-core` may import, name or assume a scheduler. Scheduler support is an adapter crate.

### The contract with a site

- A site provides one configuration (format to be designed; TOML is the assumption) and nothing else.
- The public repository carries an **example** configuration for an invented network, used by tests and documentation.
  It is not a copy of any real site with the names changed.
- The first real site is a home lab with a mixed fleet. Its configuration, and the scripts Gardener will replace there,
  live in that site's private repository and are owned by the session that looks after that lab. That session is the
  customer for the first releases. Ask it for facts about the site; do not record them here.
