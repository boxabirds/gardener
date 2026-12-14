# Gardener: technical solution architecture

Status: **proposal, for the owner's review. Nothing here is decided until it is agreed.** Like every page here it names
no real machine, address or path.

## 1. Scope and authority

This page is the **technical solution architecture**. It fixes, for every story that follows:

- the technologies and the key algorithms the system is built from;
- the static components and how they relate, and how they behave over time;
- the non-functional requirements (performance, security, reliability and the rest) and how the design meets them;
- the technical policy inside which each story's design is written, so that the designs agree with each other.

It does **not** contain:

| Not here | Where it is |
|---|---|
| Why the product exists, the problems, the actors, the journeys, the vocabulary | `baseline.md` (sections 1 and 2) |
| What a story delivers, and in what order | Ceetrix. Order is set at story creation; the safety dependencies that cannot be reordered are in `baseline.md` section 8 |
| A story's detailed design: signatures, schemas, sequences of one step | that story's design, written inside the policy of section 11 |
| A site's machines, paths, numbers and policies | the site's own configuration, in its own repository |
| Code | the workspace |

**Authority.** The baseline wins wherever the two differ. A story design that contradicts this page is wrong until this
page is amended, and the amendment comes first (`CLAUDE.md`, Coherence). Diagrams use Mermaid and are the source of
truth for the relationships they show.

## 2. Drivers

What the baseline and the first site force on the design, and what each forces.

| Driver | Consequence |
|---|---|
| Removing bytes is irreversible and the data is expensive to recreate | Safety outranks speed and availability. Every removal is the end of a verified chain and waits for a person by default (rules 3 to 5) |
| One person looks after the lab | One daemon, one state file, no cluster, no database server, no message bus. Operable with a text editor and a shell |
| The machines are mixed: Linux servers, arm64 appliances, a sleeping laptop, Macs, a storage appliance with no home folder | No resident software on a machine. Static, per-platform helper binaries. Every observation tolerates a machine being absent |
| Remote shells can lie (an exit code of zero for a missing file) | No adapter's report of success is evidence. Output is framed and counted; copies are read back |
| The scheduler is not ours, and may change | Core names no scheduler. Scheduler support is an adapter behind a trait |
| Gardener must not become a credential vault | It holds no secret. It uses the access of the host it runs on |
| The repository is public | No site fact anywhere. Example configuration is for an invented network |
| History is a purpose, not a by-product | The state outlives the bytes and is itself protected as an original |
| Terabytes cannot be hashed on every sweep | Identity by manifest; hashing at the location; sampled signatures; full hashes only where the chain demands them |

## 3. Technology and build-versus-adopt

### 3.1 Chosen technologies

All are proposals until agreed. Where a choice is a library, only its constraints are fixed here; the choice is made in
the foundations design and recorded there.

| Concern | Choice | Why | Alternatives rejected |
|---|---|---|---|
| Language | **Rust**, one workspace | Capability separation checked by the type system; static binaries for the probe; no runtime on the machines | A scripting language: no compile-time capability checking, and a runtime to install on every machine |
| State | **SQLite**, one file, write-ahead log, one writer | One person can back it up, inspect it and restore it. Transactions give event and state change atomicity. Rucio's design needs a database server; this lab should not carry one | A database server (operating cost); flat files (no transactions) |
| Content identity | **SHA-256** per file, in a **manifest**; an asset's identity is the hash of its sorted listing of (relative path, size, file hash) | Standard, verifiable with coreutils, no Gardener needed to check a bundle | Weaker checksums (Rucio's adler32 and md5 are for transfer checking, not identity) |
| Machine access | The host's own **ssh client** and keys; a transient **probe** binary (section 5.4) | Nothing installed, no sudo, no secret held | A resident helper per machine (an upgrade and a trust problem); a remote-execution framework |
| Bulk transport | **Pluggable** behind `Transport`: direct machine to machine where the two can reach each other, otherwise relayed through the daemon's host; **parallel streams** per large file | A single encrypted pipe can sit far below the link's speed (measured at the first site); parallelism recovers it | A single transfer tool for everything |
| Database snapshot | The **engine's own online-backup facility**, run inside the probe | A file copy of a live database can be torn | Copying the file; stopping the writer for every snapshot |
| Lossless encoding | Per-codec `Transform` implementations, verified by decode and hash | Same asset, different bytes | A built-in codec |
| Configuration | **TOML**, validated against a schema, with a `check-config` command | Human-edited, diffable in the site's repository | A database of settings |
| Interfaces to the outside | One **HTTP API** (for `prepare`, `release`, `where`, history, the report, proposals, answers). The **CLI**, the **web dashboard** and the **MCP server** are clients of it | One interface, so no surface can do what another cannot, and one place to authenticate | A different interface per kind of client |
| Web dashboard | A web application **served by the daemon** from assets embedded in its binary, reading the API | No second server to run; works with no outside network (no content from a third party at load) | A separate web service; a hosted dashboard |
| MCP server | A **Model Context Protocol** server run as a subcommand of the binary (`gardener mcp`), a thin client of the API, over standard input and output, and over HTTP if a site needs it | An AI agent works with Gardener as tools and resources, and the server has no authority of its own | An embedded MCP server in the daemon (a second route to the state); tools that confirm |
| Metrics | Measurements defined in core; the **Prometheus** text format served by an extension (`gardener-metrics-prometheus`), pulled by the monitoring system | Core stays free of any monitoring system; another format is another extension | Core depending on a metrics library; pushing from the daemon by default |
| Diagrams | Mermaid, in the documents | Reviewable in a diff, rendered by the host | Binary diagram files |

### 3.2 Build versus adopt

The question was settled in the proof of concept (`pocs/baby-rucio-poc-1.md`) and in `baseline.md` section 7. The
result in one table:

| Candidate | Overlap | Verdict |
|---|---|---|
| **Nomad** | None for most concepts. Partial for location (a machine's host volume) and claim (an allocation holding a volume) | Stays the scheduler. Three seams: its job list becomes claims; `where` advises its volume constraints; its event stream is an input |
| **Rucio** | Strong on most concepts | **Build small on its concepts.** It delegates transfer, has no dry run or confirm before deletion, uses weaker checksums, and costs more to run than one person's lab should carry |
| **Kubernetes caches** | `place` only | Need Kubernetes: prior art, not candidates |

Borrowed from Rucio: the state separate from storage; an owner with a budget; a time-limited claim; two-stage removal;
space pressure and least-recent use as signals; quarantine before deleting what the state does not know; approval at
the moment of commitment. Not borrowed: delegated transfer, a multi-organisation identity model, grid scale, a fleet of
daemons coordinating through a database.

## 4. Architectural rules

These decide the shape. A story's design relies on them by number (`CLAUDE.md`, Coherence, item 5).

- **A1. Planning is a pure function; effects are elsewhere.** The plan function takes the world, the policy and the
  time, performs no input or output, reads no clock, and returns a plan. A plan is data: it can be printed (the dry
  run), stored, compared, approved and replayed.
- **A2. Capability by type.** Observing, writing and removing are separate interfaces. A step is handed only those its
  action needs. "The observe-only daemon changes nothing" is checked by the compiler.
- **A3. The safety protocol lives in core, once.** Write to a temporary name, verify, rename, never overwrite. Remove only
  after another copy is read back and matches, re-checked at the moment of removal. Adapters are thin.
- **A4. An adapter's report of success is not evidence.** A copy is true because it was read back and matched; an
  observation is complete because it ends in a matching count and checksum.
- **A5. Approvals bind to evidence.** An approval names the exact copy and the verification it was given on. If the next
  sweep sees anything different, the approval is void and the proposal is made again.
- **A6. The state is separate from storage and outlives it.** Removing bytes never removes the record of them.
- **A7. Structured records are lossless forever; only unstructured exhaust may be lossy.**
- **A8. Observation over declaration.** What can be read is read, on a schedule. Projects, like copies, are proposed from
  what is seen and confirmed by a person.
- **A9. Every step is idempotent and re-checks at the moment it acts.** A crash leaves a staged name, never a wrong
  answer. A repeated step changes nothing.
- **A10. Time is injected; numbers are policy.** No clock is read and no period, threshold or count appears in code.
- **A11. Core depends on nothing outside itself.** No scheduler, transport, site, HTTP or ssh library in its dependency
  tree, enforced by a test in CI (section 5.6).
- **A12. A failed or absent observation is never read as an answer.** An unreachable machine makes its copies `stale`;
  nothing is concluded to be gone or safe from silence.

## 5. Static architecture

### 5.1 Components

```mermaid
flowchart LR
  subgraph Clients
    PERSON["Person (browser, CLI, notifier)"]
    AIA["AI agent"]
    SCHED["Scheduler (and its preparation step)"]
  end

  MCP["MCP server (gardener mcp)"]

  subgraph Daemon["gardener daemon (one process)"]
    API["API server"]
    DASH["Web dashboard (static assets)"]
    CONF["Configuration and policy"]
    LOOP["Sweep scheduler"]
    PLAN["Plan function (pure)"]
    RECL["Reclaim ranker (pure)"]
    PROJ["Project lifecycle"]
    EXEC["Executor"]
    APPR["Approvals"]
    HIST["History read model"]
    BUND["Bundle writer and verifier"]
    METR["Measurements and health"]
    CORE["Core model and safety protocol"]
  end

  STATE[("State file (SQLite)")]

  subgraph Adapters
    MET["Metrics extension (Prometheus format)"]
    OBS["Observe, Write, Remove (local, ssh)"]
    TRN["Transport"]
    SRC["Source (publisher, registry)"]
    KND["Kind"]
    XFM["Transform"]
    SNP["Snapshot (engine)"]
    SAD["Scheduler adapter (read side)"]
    NOT["Notifier"]
  end

  subgraph Locations["Machines and stores"]
    PROBE["Probe (transient)"]
    BYTES[("Bytes")]
  end

  PERSON --> API
  PERSON --> DASH
  DASH --> API
  AIA --> MCP
  MCP --> API
  SCHED --> API
  API --> HIST
  API --> PROJ
  API --> APPR
  LOOP --> PLAN
  PLAN --> CORE
  RECL --> CORE
  PROJ --> PLAN
  PLAN --> EXEC
  RECL --> APPR
  APPR --> NOT
  EXEC --> OBS
  EXEC --> TRN
  EXEC --> SNP
  EXEC --> BUND
  CORE --> STATE
  HIST --> STATE
  SAD --> LOOP
  SRC --> EXEC
  KND --> CORE
  XFM --> EXEC
  OBS --> PROBE
  TRN --> PROBE
  SNP --> PROBE
  PROBE --> BYTES
  CONF --> PLAN
  METR --> STATE
  MET --> METR
```

### 5.2 Components and crates

| Component | Responsibility | Owns | Crate (proposed) |
|---|---|---|---|
| Core model | The eleven words as types, the states as queries over the model, the safety protocol, the event schema | The model and every invariant on it | `gardener-core` |
| Plan function | World, policy and time to a plan. Pure | Plan data and its reasons | core |
| Reclaim ranker | A location above its high watermark to one ranked batch. Pure | The ranking | core |
| Executor | Runs a plan's steps through capabilities: re-observe, act, read back, record | Step state machines | core |
| Project lifecycle | The state machine of a project, templates, budgets, attribution proposals, dispositions | Project state and transitions | `gardener-project` |
| Web dashboard | The state of the system in one look; proposals with evidence; history; answers from a person. Read-mostly | The pages and their data requests, nothing else | `gardener-dashboard` |
| MCP server | The API as tools and resources for AI agents. No confirm, no remove | The tool and resource definitions and their descriptions | `gardener-mcp` |
| History read model | Answers *where, which version, when, who* from the state | Query definitions | `gardener-history` |
| Bundle writer and verifier | The archive format; readable and verifiable without Gardener | The bundle layout | `gardener-bundle` |
| Configuration | Site configuration schema, validation, `check-config` | The schema | `gardener-config` |
| State store | The state file: schema, migrations, transactions | The tables | `gardener-store-sqlite` |
| Probe and its protocol | The framed protocol and the transient helper | The protocol | `gardener-probe-proto`, `gardener-probe` |
| Locations | A local directory, and any location over ssh through the probe | Observation and writing at a location | `gardener-location-local`, `gardener-location-ssh` |
| Transports | One per way of moving bytes | Routes and their streams | `gardener-transport-*` |
| Transforms | One lossless encoder per codec | Encoding properties | `gardener-transform-*` |
| Kinds | One per asset kind; database snapshot is a kind | Identity, recognition and guard for the kind | `gardener-kind-*` |
| Database engines | A `Snapshot` per engine, compiled into the probe | Engine-specific backup and checks | `gardener-engine-*` |
| Sources | A publisher, a container registry, a local folder | Reading from outside | `gardener-source-*` |
| Scheduler adapters | Read the job list for demands; the preparation-step client | The mapping from a scheduler's jobs to claims | `gardener-sched-*` |
| Measurements and health | The named measurements of the system and its health, derived from the state and events; no format, no endpoint | The measurement names, kinds and labels | core |
| Metrics extensions | Render the measurements in one monitoring system's format and serve them on a configured endpoint | The format and the endpoint | `gardener-metrics-*` (the first is `gardener-metrics-prometheus`) |
| Host extensions | Render a host's own files from the site's configuration, check them against the host contract, optionally apply them once. Deployment tooling: never in the daemon, never a supervisor | The mapping from configuration to one host's files | `gardener-host-*` (systemd, Nomad, Kubernetes) |
| Notifiers | Put a proposal in front of a person and take the answer; the first is the daemon's own inbox | Delivery | `gardener-notify-*` |
| Identity | The hash and signature algorithms of 6.2 | The identity schemes | `gardener-identity` |
| Sweep and report | The sweep runner, and the report read model | The sweep and the report | `gardener-sweep`, `gardener-report` |
| Build checks | The read-only build check and the dependency check (5.6), run in CI | The checks | `xtask`, `gardener-ring0-tests` |
| Test kit | The simulated fleet, fault injection, contract suites, generators | Test infrastructure | `gardener-testkit` |
| Runtime | The daemon's process: start, health, stop, reload, its own sweep timer, the post-sweep hooks, status, diagnostics (story 73) | The process life and the hook registry | `gardener-runtime` |
| API | The HTTP API framework: versions, resource registry, errors, pages, evidence, channels and identity, the static-file hook, the one table of hostile characters, the resource contract suite (story 73) | The interface every surface is a client of | `gardener-api` |
| Resources | The resource modules that serve the data of slices 1 to 6 (story 73); later stories add their own modules | The resource definitions | `gardener-resources` |
| Client | The typed client over the daemon's local channels, and the in-process client over the same dispatcher, used by the CLI and the MCP server (story 73) | The client side of the interface | `gardener-client` |
| Surface tests | Test only: the parity tests between the dashboard's page-data manifest, the MCP server and the CLI (story 74); no product crate depends on it | The parity checks | `gardener-surface-tests` |
| Daemon and CLI | Composition only: wires the above from configuration | Nothing else | `gardener` |

### 5.3 Capability interfaces

Each is a trait in core, implemented in an adapter crate. Signatures are a story's design; the **guarantees** are
fixed here, and each interface has one owner story in `traceability.md`.

| Interface | Responsibility | Guarantees fixed here |
|---|---|---|
| `Observe` | List, size and describe what a location holds, and its capacity | Returns a complete observation or an error, never a partial one (A4, A12). Hashing happens at the location. Capacity reports physical and logical bytes and the filesystem type |
| `Write` | Stage a file, then commit it by rename | Writes only under a temporary name; commit checks the expected content hash; never overwrites |
| `Remove` | Quarantine a copy, delete a quarantined copy, or restore a quarantined copy to where it was | Three operations. Quarantine and delete each receive a **guard** and check it themselves, at the location: the path is inside the managed root, is not a link, has no process holding it open, was not written recently, and every file matches its manifest. Quarantine renames within the volume; delete is accepted only for a copy already in quarantine. Restore renames a quarantined copy back to its original path, within the volume, and never over an existing file; it is how a removal refused at the moment of delete is undone. The caps, the off switch and the claims check of rule 13 are enforced in core before quarantine or delete is called, never by the adapter |
| `Verify` | Compute a copy's content identity at its location, by one named verifier | Read-only, like `Observe`. Each implementation is one verifier (the probe's own hash, or the host's own checksum tool run separately), and says which it is; two verifications agree only when they come from the two different verifiers (rule 12). A verifier's report of success is not evidence until it is compared with the expected identity in core |
| `Transport` | Choose a route and move bytes between two locations | Reports progress; honours the per-route stream cap; never decides what to move |
| `Transform` | Encode and decode a stream losslessly | Declares its properties: round-trips exactly, deterministic, needs a job. Decode of encode returns the exact bytes |
| `Kind` | Recognise copies (unverified until read back in full), compute identity, and, once a kind has guard facts of its own, supply them to the guard | Identity is by content. A new kind is a new implementation and nothing else. The guard is built in core without `Kind` until a story needs a kind-specific guard fact (a live pack, a database's writer); the guard method of `Kind` arrives with that story |
| `Source` | Open a stream from outside | Independent of kind: a lake asset has a kind and no source |
| `Snapshot` | Take and check a snapshot of a live database | Runs at the location, inside the probe, through the engine's backup facility. Checks by the engine's integrity check and by row counts |
| `Bundle` | Write and verify a project's archive | The bundle verifies with coreutils alone |
| `Scheduler` (read side) | List the demands a scheduler's jobs imply | Read only. The write side (`prepare`, `release`, `where`) is the daemon's own API |
| `Notifier` | Deliver a proposal, return answers | An answer is authenticated as a person's (section 10.2); a missing answer means do nothing |
| `StateStore` | Persist the state | One writer; event and state change in one transaction; events are never updated or deleted; events are read newest first, in pages, each resumed by a cursor that names the last event returned. Named to avoid clashing with the location role `store` |
| `HostTarget` (deployment tooling) | Render, check and optionally apply the files that run the daemon under one host | Output satisfies the host contract (9.1). `apply` uses the access of the person running it and stores nothing. It is not part of the daemon |
| `Clock` | The current time | The only source of time in the system (A10) |

### 5.4 The probe

The probe is a transient helper, not a resident one. The daemon pipes the `gardener-probe` binary to a location over the host's
access, runs it from a temporary folder, reads framed output, and leaves nothing running.

- A **static binary per platform** does not depend on what is installed.
- **Framing.** Output ends in a trailer holding a count and a checksum. Without a matching trailer the observation is an
  error and the copies are `stale`. Exit status is never consulted.
- **Protocol versioned.** The daemon refuses a probe whose protocol version differs from its own.
- **Capability by flag.** It changes nothing but its own temporary folder, removed afterwards, unless started with the write flag, which the ssh adapter passes only to a step
  holding `Write` or `Remove`.
- **Structured arguments, never shell strings.** A file name is data; it never passes through a shell. The second
  verifier of rule 12, the host's own checksum tool, is run the same way: locally as a process with the path as one
  argument, and over the host's access through one fixed command text that reads the path from standard input and
  hands it to the tool as one argument. Only the hash is read from its output, and core compares it.
- **What it does at the location.** Sampled signatures, full hashes, free space (physical and logical), the open-file
  check, recognition of a database by its file header, whether a process has it open for writing, the filesystem's type,
  and, for a database, the engine's snapshot and checks.
- **No fallback is built speculatively.** A location that cannot run a binary could use a fixed set of read-only
  commands with the same framing; this is built only if a real location needs it.
- **Integrity.** The binary is released as a build artifact and its hash is pinned in the site's configuration; the daemon
  checks the hash before each use (section 10.2).
- A read-back after a write can be answered by the page cache. `verify` after a write bypasses or drops the cache where
  the platform allows, and the sweep re-verifies on a schedule.

### 5.5 Client surfaces

- **One interface.** The HTTP API is the only way anything reads or changes Gardener. The CLI, the dashboard and the MCP
  server are clients. A capability added to the API is, in the same story, offered or deliberately withheld on each
  surface.
- **Authority is by client identity, not by surface.** An AI agent through the MCP server has the authority of an AI agent,
  whatever it connects through. An answer to a `confirm` is accepted only from an identity that is a person's.
- **The MCP server offers** read tools and resources (the report, projects, proposals, assets, copies, locations, history
  queries, events), `prepare`, `release`, `where`, declaring results, and objecting to or holding an action. It offers no
  tool that confirms, removes, or writes configuration.
- **Results are bounded and labelled.** Every tool result is paginated, states the evidence it rests on, and, for a refusal
  or "not yet", says what would change it. Tool descriptions are part of the interface and are versioned with it.
- **Until a person can be authenticated (10.2), the dashboard is view-only** and a person's answers are made from the CLI, as
  the operating-system user running it.
- **The dashboard** reads through the API with pagination, never triggers a sweep by being opened, and never blocks the
  writer. Its pages are the headline, locations, projects, proposals, earmarked copies, history and events, and sweep
  health. Which are in the first release is a story's decision.
- **Only the daemon's own timer starts a sweep in the first release.** No surface (CLI, API, dashboard, MCP server)
  requests a sweep from a running daemon; a request for one is a later story. The CLI's one-off sweep runs only when no
  daemon holds the state.
- **The CLI reaches the API** over the daemon's local channels or, when no daemon answers, through the same dispatcher
  in its own process; commands that need no state, or that compute from a file given on the command line, use neither.
- **Parity.** What a person can see on the dashboard, an AI agent can read through the MCP server, except a person's
  answers (confirming, stating a class, recording or explaining a comparison, answering about a project).
  Both are tested (section 12).

### 5.6 Dependency rule

`gardener-core` depends on nothing outside itself. A test in CI fails if its dependency tree contains an adapter, a
scheduler client, an HTTP client or an ssh library. The daemon crate is composition only. An adapter depends on core and
on one outside system, and on no other adapter.

### 5.7 Extensions and hosts

`baseline.md` section 11 fixes the separation of concerns. This is how it is built.

```mermaid
flowchart LR
  subgraph Core["Standalone: daemon, state, surfaces, inbox"]
    CORE["gardener-core"]
    DAEMON["gardener daemon (composition)"]
    CORE --- DAEMON
  end
  subgraph Ext["Extensions (optional, chosen by configuration)"]
    SN["gardener-sched-nomad"]
    MP["gardener-metrics-prometheus"]
    LS["gardener-location-ssh"]
    NT["gardener-notify-*"]
  end
  subgraph HostExt["Host extensions (deployment tooling)"]
    HS["gardener-host-systemd"]
    HN["gardener-host-nomad"]
    HK["gardener-host-kubernetes"]
  end
  subgraph Hosts["Hosts (run and restart the daemon)"]
    SD["System unit"]
    NJ["Nomad job"]
    K8["Kubernetes deployment"]
  end
  NOMAD["Nomad"]
  PROM["Prometheus"]
  SN --> CORE
  MP --> CORE
  LS --> CORE
  NT --> CORE
  DAEMON --> SN
  DAEMON --> MP
  SN -- "reads job list, prepare client" --> NOMAD
  PROM -- "scrapes" --> MP
  HS -- "renders" --> SD
  HN -- "renders, applies once" --> NJ
  HK -- "renders" --> K8
  SD -- "runs and restarts" --> DAEMON
  NJ -- "runs and restarts" --> DAEMON
  K8 -- "runs and restarts" --> DAEMON
  NOMAD --- NJ
```

| Outside system | Relationship | Where it lives | Direction |
|---|---|---|---|
| **Nomad** as the scheduler | Reads the job list to make claims; the preparation step calls `prepare`; its event stream is an input | `gardener-sched-nomad`, an adapter behind `Scheduler` | Gardener reads; the job calls Gardener |
| **Nomad** as the host | Runs and restarts the daemon, places it on the controller | `gardener-host-nomad` renders and checks the job file against the host contract (9.1) and may submit it once. Nomad then owns the process | Nomad controls the process. The daemon never calls Nomad to manage itself, and the extension is not running while the daemon runs |
| **Kubernetes** | The same two roles: a scheduler adapter, and a host extension that renders the manifests. A reconciling operator is possible later and is a separate story | `gardener-sched-kubernetes`, `gardener-host-kubernetes` | As above |
| **Prometheus** | Scrapes the measurements | `gardener-metrics-prometheus`, an output extension | Prometheus pulls; Gardener takes nothing from it |
| **systemd** | The host on a plain machine | `gardener-host-systemd` renders the unit | As the Nomad host |
| **Alertmanager and dashboards** | Alert rules and dashboards over the metrics | The site's repository. Example rules for the invented network ship in the deployment examples | Not Gardener's |

- **Composition.** Extensions are crates linked into the daemon at build time and enabled by the site's configuration;
  there is no dynamic loading, so what runs is what was built and tested. A release binary carries the first-party set;
  a site that enables none still has a working daemon.
- **Extensions never reach into one another** and are tested by the contract suites of their trait. Core's dependency test
  (5.6) covers them all.
- **A monitoring system is never an input to a decision** (A4). Free space comes from the probe, not from a metric.
- **Metrics are measurements first.** Core defines them (a name, a kind, and bounded labels); an extension only renders
  them. Section 10.5 sets the naming and label rules.

## 6. Data architecture

### 6.1 The state

One SQLite file on the machine that runs the daemon. The tables are the baseline's: `asset`, `location`, `copy`, `claim`,
`relation`, `event`, `action`, `project`, `database`, and `schema_migration`, which is bookkeeping and not a concept.

```mermaid
erDiagram
  PROJECT ||--o{ CLAIM : holds
  PROJECT ||--o{ RELATION : "uses or produced"
  PROJECT ||--o| LOCATION : "workspace in"
  PROJECT ||--o{ DATABASE : owns
  ASSET ||--o{ COPY : "has"
  LOCATION ||--o{ COPY : "holds"
  ASSET ||--o{ RELATION : "from or to"
  ASSET ||--o{ CLAIM : "named by"
  LOCATION ||--o{ CLAIM : "at"
  DATABASE ||--o{ ASSET : "snapshot-of"
  ACTION ||--o{ EVENT : "records"
  COPY ||--o{ EVENT : "about"
  PROJECT ||--o{ EVENT : "about"
```

- **`copy` is rebuilt from observation.** Nobody types into it.
- **`event` is append-only.** It is enforced by the store's interface and by a database trigger, so a defect in a client
  cannot rewrite history.
- **One transaction per state change and its event.** A state change without its event cannot be committed.
- **Observations that change nothing record one summary event, not one per file.** This keeps the event table's growth
  tied to what changes, not to how often the lab is looked at.
- **The first observation of a location records one summary event for the first look, not one event per file.** A
  location with no earlier complete observation in the state is seen for the first time: every copy row it creates is
  recorded by that one summary event (marked as the first look, with the counts and capacity), so the largest single burst
  of the event table is one event, not one per file on the location. From the second complete observation of a location,
  each copy that appears, changes, disappears or reappears has its own event, as before. A state rebuilt from history alone
  has no earlier complete observation, so its next observation of each location is again a first look. A first look is
  a complete observation of the **whole** location (all its configured observe roots); an observation scoped to some
  folders (the hashing passes of recognition) is never a first look and never ends one.
- **Recognition records one event per folder, not one per file.** When a kind recognises, attaches, verifies or
  detaches a folder of an asset, it records one event for that folder, whose evidence carries the folder's root and the
  number of rows it covers; the rows' own changes are mutations in the same transaction. This holds at the first
  recognition of a location and after it, so the first recognition of a large store is one event per folder, not one
  per file.
- **Schema migrations are forward-only and versioned.** The daemon refuses a state file newer than itself. A table is
  created by a migration of the first story that uses it, so the ten tables arrive with the stories that need them and
  never as empty scaffolding.
- **The state file is a database, and an original.** It is protected by the same `Snapshot` mechanism as any database,
  placed in a store and offsite, and each project's provenance is also written into its bundle.
- **Project proposals and decisions are `project.*` events, never a table.** Story 75's migration adds a unique index
  on the project's name and indexes for attribution, and no new table.
- **One daemon per state file, guarded.** The daemon takes an exclusive lock on the state file at start and refuses to run if it cannot, so two hosts that both start one (a restart that overlaps its predecessor) cannot both write.
- **Single writer.** One daemon, write-ahead logging, readers (the CLI and the API's read paths) do not block the writer.
- **Per-location leases.** A step that writes to a location takes a lease row with an expiry, so one writer per location
  holds across a daemon crash. Leases arrive with the first story that runs two writing steps at once (transfers);
  until then one process holds the instance lock and runs its writing steps one after another, which already gives one
  writer per location.

### 6.2 Content identity

- **Asset identity.** For a file, SHA-256. For an asset of several files, SHA-256 of the sorted listing of (relative path,
  size, file hash). A manifest written when the asset enters a store records it.
- **Recognising a copy elsewhere.** Size, plus a sampled signature (hash of blocks at chosen offsets), at the location.
  A sampled match is unverified, never proof.
- **Full hashes are taken only** when an asset is adopted, before any removal, and on the scheduled re-verify. Hashing runs
  at the location.
- **A changed asset is a new version**, never an overwrite. A name is a hint.

### 6.3 Bundle format

A project's bundle is written to a store and is self-describing:

- a manifest of every file with its SHA-256 and encoding, in the format `sha256sum -c` reads;
- the project's provenance (what it used, at what version, when, where; what it produced), built from events;
- the project's description and its declared results files, unmodified;
- optionally a `summary/` folder.

It is versioned, readable with ordinary tools, and verified without Gardener. Its class is the highest class of what it
holds.

## 7. Key algorithms

Descriptions of what each does and what it relies on. Detailed forms belong to the story that builds it.

### 7.1 Planning

The plan function derives the states of the baseline (tracked, untracked, claimed, idle, unprotected, stale, earmarked,
unattributed) as queries over the world, evaluates policy against copies and claims, and emits **steps, each with a
reason**. It is deterministic and idempotent: planning twice gives one plan; an unobserved location yields no
conclusion. Steps are ordered by their dependencies (a `retire` is after the `verify` it depends on). Properties are
checked by generated worlds (section 12).

### 7.2 Complete observation

A location is observed by running the probe, which streams records and ends with a trailer (count, checksum). The daemon
compares both. A mismatch, a missing trailer, a protocol mismatch or a timeout fails the observation as a whole; the
location's copies become `stale` and nothing is concluded.

### 7.3 Recognition and attribution

- **Recognition.** Each `Kind` proposes matches from an observation; identity is confirmed by manifest, or, for an
  unverified copy, by size and sampled signature, with full verification before any removal.
- **Attribution.** Observed bytes, claims and job names are grouped into **proposed projects** by shared path prefix,
  the jobs and claims that name them, and the time they were last active, scored for confidence. The grouping heuristic
  is a story's design; the constraints here are that a proposal states its evidence, one decision confirms it, and a wrong
  guess is undone by a single action. Bytes that fit no confirmed project belong to `unattributed`.

### 7.4 Safe write

Stage under a temporary name; send; read back at the destination and compare to the expected hash; commit by rename;
record. A crash leaves a staged name that the next sweep reports and a later step removes. Nothing is visible under its
real name until it is verified.

### 7.5 Safe removal and the earmark window

Removal is two-stage. `retire` **earmarks** a copy, with the evidence it relied on, and the bytes are removed only when
the window ends **and** the evidence still holds, re-checked at that moment, with another verified copy read back. The
window depends on recoverability: none when another verified copy exists; longer when it is the last copy of
something regenerable or the source of a lossy step. Lengths are policy. An earmark can be lifted before the window
ends. A removal needs two independent verifiers to agree (the probe's hash, and the host's own checksum tool run separately over the copy that remains), and, in the first releases, applies only to `refetchable` copies (7.12) and to synthetic assets. A synthetic asset (baseline glossary) has no other copy: it is the last copy of something regenerable, so its window is the longer one, and its two verifiers check the copy to be removed against the identity recorded in Gardener's own creation event. A removal refused at the moment of delete restores the copy from quarantine to its original path, never over an existing file. Where a site is in `quarantine` mode (section 13), the copy is renamed into a quarantine folder on the same volume instead of deleted; the rename is atomic and reversible, and a quarantined copy frees no space until the quarantine is emptied. Removal ends with a read-back that the bytes are gone and a measurement of the space freed.

### 7.6 Approval binding

An approval is bound to a **digest of the evidence**: the copy, the verification events and the plan step it was given
on. At the moment of action the executor recomputes the digest from the current state. If it differs, the approval is
void and the proposal is made again. An approval has an approval level (`automatic`, `announce`, `confirm`) fixed by
policy, with `confirm` forced for the first run of an action at a site and for any removal by default.

### 7.7 Reclaim ranking

A sweep that finds a location above its high watermark builds one batch, ranked by policy. The default order: copies with
another verified copy and no live claim; then the exhaust of archived projects; then the working data of paused projects
once their bundle is verified. Never an original with too few copies, never anything under a live claim. Ranking is by
**physical** bytes freed. A proposal states "up to" because a location that keeps snapshots may free nothing; the sweep
after each removal measures what was freed and records it. Reclaim stops at the low watermark.

### 7.8 Archive pipeline

A finished project is frozen; its index (manifest, provenance, results) is built deterministically; the bundle is
written under the safe-write protocol to a store and, if policy says, offsite, encoded losslessly while copying if policy
says, and verified by decode and hash. **Archiving is complete here.** An optional summary is a **job** run by the
scheduler: Gardener requests it, registers the result as a derived asset flagged `lossy`, records the tool, model version
and prompt, and never lets its absence undo the bundle. Retirement of the working data is then proposed by class and
disposition, as the baseline defines.

### 7.9 Database snapshot

At the location, inside the probe, the engine's online-backup facility copies a consistent state into a staged name. The
checks are the engine's integrity check, row counts taken in the same consistent view as the snapshot, and the content
hash after the snapshot is read back at its destination. A location whose filesystem type is a network filesystem is
refused for a database as an **admission rule over an observed fact**, so it holds even if the configuration is wrong.
A *final* snapshot needs the writer stopped: Gardener proposes it with the evidence (what holds the file open), and a
person or the scheduler does it. A live database is never moved and its files are never copied directly.

### 7.10 Claims and `prepare`

A claim names an asset, a location and a project, and expires. `prepare` has a **fast path**: if every asset is verified
at the location and was observed recently enough (policy), the answer is paths with no input or output. Otherwise it
starts `place` and answers "not yet" with the reason, the progress and an estimate from measured link speeds. A job that
dies without releasing is covered by expiry. An estimate that is wrong is a defect, not a nuisance.

### 7.11 Transfer scheduling

One writer per location; a cap on parallel streams per route; a cap on bytes removed per run; large files use parallel
streams. Routes prefer a direct path between two locations when both can reach each other, and relay through the daemon's
host otherwise. The caps are policy.

### 7.12 Evidence that a copy is refetchable

A copy is classed `refetchable` only when its bytes match what the publisher publishes. For a file, its hash equals the
publisher's published checksum for that revision; for an asset of several files, every file does. Where a publisher gives
no checksum, the asset is not `refetchable`: it stays unclassified and is protected as if it were an `original`. The
comparison is made against the source named in the asset's provenance, and the result and its source are recorded as an
event. This is what bounds the loss of an early removal to a re-download.

## 8. Runtime views

### 8.1 A sweep

```mermaid
sequenceDiagram
  autonumber
  participant T as Timer (in the daemon)
  participant D as Daemon
  participant P as Probe at location
  participant S as State file
  participant N as Notifier
  T->>D: start sweep
  loop each location
    D->>P: run probe (read-only), over the host's access
    P-->>D: framed records and trailer
    alt trailer matches
      D->>S: record observation, copies, one summary event
    else mismatch, timeout or no trailer
      D->>S: mark copies stale, record failure
    end
  end
  D->>D: plan(world, policy, now) and reclaim
  D->>S: record plan and proposals
  D->>N: propose (batched)
  N-->>D: answers, if any
  D->>D: run steps the policy allows automatically
```

### 8.2 `prepare`

```mermaid
sequenceDiagram
  autonumber
  participant J as Job preparation step
  participant A as API server
  participant S as State file
  participant E as Executor
  participant R as Source or store
  participant L as Location
  J->>A: prepare(project, assets, location, until)
  A->>S: create claim (expires)
  alt every asset verified here and recently observed
    A-->>J: paths (no input or output)
  else something is missing
    A-->>J: not yet, with reason, progress and estimate
    A->>E: place missing assets
    E->>R: read
    E->>L: stage, send, read back, commit by rename
    E->>S: record copy and events
    J->>A: prepare again
    A-->>J: paths
  end
  J->>A: release(claim) on job end
  A->>S: end claim, record use
```

### 8.3 Safe write at a location

```mermaid
sequenceDiagram
  autonumber
  participant E as Executor
  participant W as Write capability
  participant P as Probe at destination
  participant S as State file
  E->>S: re-check preconditions
  E->>W: stage(path)
  W->>P: create temporary name
  E->>P: send bytes (parallel streams for large files)
  E->>P: read back and hash at the destination
  P-->>E: hash and count
  alt hash equals expected
    E->>W: commit (rename)
    E->>S: record copy and event
  else mismatch
    E->>W: discard temporary name
    E->>S: record failure, propose retry
  end
```

### 8.4 Archive and retire

```mermaid
sequenceDiagram
  autonumber
  participant R as Researcher
  participant D as Daemon
  participant B as Bundle writer
  participant ST as Store and offsite
  participant O as Owner
  participant E as Executor
  R->>D: project finished
  D->>D: freeze, no new claims
  D->>B: build index (manifest, provenance, results)
  B->>ST: write bundle under the safe-write protocol
  B->>ST: verify every file by decode and hash
  ST-->>D: verified
  opt summary requested
    D->>D: request summary job from the scheduler
    D->>D: register derived asset, lossy edge, tool and model recorded
  end
  D->>O: propose retiring working data (up to X freed)
  O-->>D: confirm, bound to evidence
  D->>E: earmark copies
  Note over E: window ends, evidence re-checked
  E->>E: remove, read back, measure space freed
  E->>D: record events, project archived
```

### 8.5 Reclaim batch

```mermaid
sequenceDiagram
  autonumber
  participant D as Daemon
  participant S as State file
  participant N as Notifier
  participant O as Owner
  participant E as Executor
  D->>S: read copies, claims, capacity
  D->>D: location above high watermark
  D->>D: rank candidates, physical bytes freed
  D->>N: one batch, up to X freed, risk, evidence per item
  N->>O: deliver
  O-->>N: approve all, some or none
  N-->>D: answers
  D->>D: bind each approval to its evidence digest
  loop each approved item
    E->>E: re-check evidence at this moment
    alt evidence unchanged
      E->>E: earmark, then remove when the window ends
    else changed
      E->>D: approval void, propose again
    end
  end
  D->>S: record freed space measured at the next sweep
```

### 8.6 Database protect

```mermaid
sequenceDiagram
  autonumber
  participant D as Daemon
  participant P as Probe at the database's location
  participant X as Database engine
  participant ST as Store
  D->>D: admission rule, filesystem type is not a network filesystem
  D->>P: snapshot(database)
  P->>X: online backup into a staged name
  X-->>P: consistent snapshot
  P->>X: integrity check and row counts
  P-->>D: snapshot meta, hash, checks
  D->>ST: place snapshot (safe write)
  D->>ST: read back, hash, integrity check, row counts
  ST-->>D: verified
  D->>D: record asset of kind database snapshot, snapshot-of the database
```

### 8.7 A history question

```mermaid
sequenceDiagram
  autonumber
  participant Q as Researcher, owner or AI agent
  participant A as API server
  participant H as History read model
  participant S as State file
  Q->>A: uses project, outputs project, used asset, timeline
  A->>H: query
  H->>S: read claims, relations, events
  S-->>H: rows
  H-->>A: where, which version, when, who (each labelled used or last seen at)
  A-->>Q: answer
```

## 9. Deployment and process model

```mermaid
flowchart TB
  subgraph Controller["Controller machine"]
    DAEMON["gardener daemon (service unit)"]
    STATEF[("State file")]
    CLI["gardener CLI"]
    MCPS["gardener mcp"]
    DAEMON --- STATEF
    CLI --> DAEMON
    MCPS --> DAEMON
  end
  subgraph Fleet["Machines"]
    M1["Machine with probe on demand"]
    M2["Machine with probe on demand"]
  end
  subgraph Storage["Stores"]
    STORE[("Store")]
    OFFSITE[("Offsite")]
  end
  BROWSER["Browser (dashboard)"]
  AIC["AI agent (MCP client)"]
  SCHEDSVC["Scheduler (separate)"]
  BROWSER --> DAEMON
  AIC --> MCPS
  NOTIF["Notifier channel"]
  PUB["Outside sources"]
  DAEMON -- "ssh, host's access" --> M1
  DAEMON -- "ssh, host's access" --> M2
  DAEMON --> STORE
  DAEMON --> OFFSITE
  DAEMON --> NOTIF
  DAEMON --> PUB
  SCHEDSVC -- "prepare, release, where" --> DAEMON
  M1 -. "bulk bytes, direct" .-> STORE
```

- **One daemon per site, one state file, one writer.** The CLI is a client of the API, over the daemon's local channels
  or the in-process dispatcher; commands that need no state (`check-config`, `sim`, `observe`, `compare format`,
  `version`) open nothing, and commands that sweep or touch a location (`sweep --once`, `synthetic write`,
  `copies verify`) are refused while a daemon holds the state. In the write-capable build the daemon's own timer runs
  the same fleet sweep as `sweep --once`, including the removal chain of synthetic assets (rule 13); in the read-only
  build it changes no managed or observed folder.
- **No host is the default.** The daemon is host-neutral; a site picks a host, and the host's extension packages it. The
  host, never the daemon, starts, restarts and stops it. A scheduler as host needs care, because the scheduler depends on
  Gardener to prepare assets and Gardener's own task must never wait on itself; the conditions are in 9.1.
- **The probe is transient.** Nothing resident on a machine, nothing installed, no sudo.
- **The dashboard and the API listener speak plain HTTP.** Gardener terminates no TLS and holds no certificate or key. A
  site that wants encryption in transit runs a proxy in front of the listener, which is the site's, as the host is. There
  is no network listener unless the site's configuration names one (`[api] listen` holds the word `loopback` or an
  interface name, never an address). The shipped example names `loopback`, which is the intended default; binding beyond
  loopback is the site's decision and its proxy's concern. The local sockets of the host contract need no listener.
- **Hosting.** The same daemon runs under any of three hosts (`baseline.md` section 7): a system unit, a scheduler's job, or
  an operator on Kubernetes. Nothing in core assumes which. What every host gets is the contract in 9.1.
- **Crash recovery.** On start the daemon reads the state, releases expired leases, reports staged names it finds, and
  re-plans. Steps are idempotent (A9), so nothing is "resumed": the plan is made again from the evidence.

### 9.1 The host contract

What Gardener provides to any host, and what it asks of one. A host extension (5.7) generates files that satisfy it; the daemon contains no host code.

| Gardener provides | A host provides |
|---|---|
| **One foreground process**, no daemonising, one configuration path and one state directory as arguments | **Placement** on the machine that has the access Gardener needs (the controller). The daemon uses the host's access and holds no secret |
| **Liveness and readiness** endpoints: live when running, ready when the state is open, migrated and locked | **A persistent state directory**, and a persistent place for the probe artifacts |
| **A graceful stop** on the termination signal: finish the step in hand at an atomic point, never mid-rename, leave staged names for the next start; a stop timeout long enough for that is the host's to set | **Restart on failure**, with a back-off |
| **A guard against two instances** (the lock in 6.1): a second start refuses | **At most one instance**: never a replacement started before its predecessor has stopped, though the guard is the backstop |
| **Diagnostic output on standard output and error**, structured, and no secret in it | **Collection** of that output |
| **Reload of configuration** on a signal, validated before it takes effect | **A way to deliver a new configuration** from the site's repository |

**A scheduler as host** (the Nomad case) is supported when the daemon's task: runs on the controller, with the access the
daemon needs; makes **no `prepare` call** for itself and has no dependency on one; has a persistent state directory; and
has its placement constrained to that one machine. Its restart behaviour, its drain behaviour and how it stops a task
must be checked against the version in use **[open]**, because the guard in 6.1 is what keeps a misbehaving overlap from
corrupting the state. `gardener-host-nomad` renders the job file and checks these conditions; its example is for the invented network, and the site's real
one lives in the site's repository. The extension is built only after the behaviour above is checked.

## 10. Non-functional requirements

Numbers are not invented here. Each budget names an owner and is filled by the site's policy or by measurement at the
first site (section 14).

### 10.1 Safety and integrity

| Requirement | How the design meets it | Verified by |
|---|---|---|
| No byte is removed without another verified copy read back | A3, A5, 7.5 | layer 1, 2 properties |
| A torn or partial copy is never visible | 7.4 | layer 2, 3 |
| An original never has fewer copies than policy requires without the report saying so | 7.1 | layer 1, 5 |
| A lost or lying machine cannot cause a removal | A4, A12, 7.2 | layer 2 |
| A database is never copied as files | 7.9 | layer 2, 3, 5 |
| A copy is classed `refetchable` only on evidence, and a removal needs two independent verifiers | 7.5, 7.12 | layer 1, 2, 3 |
| History survives the bytes and the state file | A6, 6.1 | layer 5 |

### 10.2 Security

**Assets worth protecting:** the bytes (some are expensive or licensed), the integrity of the removal chain, the state (it
names every project and path), and the authority of Gardener itself, the `Remove` capability being the dangerous one.

| Threat | Mitigation |
|---|---|
| Gardener becomes a credential store | It holds no secret (rule in `baseline.md` section 4). It uses the access of the host it runs on. Configuration holds public verifiers (host keys, probe hashes), never secrets |
| A tampered or substituted probe | The probe binary's hash is pinned in the site's configuration and checked before each use. The release process and who signs it is **[open]** |
| A machine lies or is replaced | Host keys pinned; observation framed and counted; copies read back (A4) |
| A name lies (a link, a path escaping the managed root, a folder that looks finished and is live) | The guard, checked at the location at the moment of removal |
| A file name used to inject commands | Structured arguments only; no file name passes through a shell |
| A client calls `release` for another project's claim, or `prepare` for a huge set | Clients are authenticated; a claim names its project; per-client limits are policy |
| An AI agent or a script confirms a removal | `confirm` waits for a person: answers are authenticated as a person's, and an AI agent can object but never confirm. The MCP server has no tool that confirms or removes, so even a misled AI agent cannot cause a removal |
| Instructions hidden in data an AI agent reads (a file name, a project description, summary text) | What Gardener returns is data, labelled as such. The MCP server offers no authority that data could be turned against: a misled agent can at most prepare, release, object or declare results for its own project. Per-client limits are policy |
| The dashboard attacked from a web page (forged requests, injected script) | Served by the daemon over plain HTTP, bound only where the site configures it, loopback in the shipped example (TLS is a proxy the site runs, section 9); every state-changing request is authenticated and protected against forgery; content is escaped; the dashboard loads nothing from a third party; a confirmation needs a fresh authentication as a person |
| An AI agent with a shell runs the CLI as the owner's user, including `gardener projects adopt` | **Known limit of the first release, accepted.** The CLI authenticates by the operating system's identity (a local socket owned by the daemon's user), so a process running as that user, an AI agent with a shell included, can make every answer the CLI offers: adopting, rejecting or editing a project proposal, stating a class, recording a comparison, and confirming a retire proposal (story 72). None of the project, class and comparison answers removes or writes a byte; a confirmed retire proposal can remove only a synthetic asset Gardener itself created, in a scratch folder, through quarantine (rule 13), so the most such a process can lose is Gardener's own synthetic bytes. The MCP server is unaffected (it has no answer tool). Closing it needs a way to tell a person from a process running as the same user, which is the open question of how an answer is tied to a person (10.2, section 14) |
| An approval replayed against changed evidence | Approvals bind to an evidence digest (A5) |
| The state file tampered with | Events are append-only, enforced by a trigger and the store's interface. The file is protected as an original and its permissions are the owner's only |
| Sensitive data in bundles | Bundles hold project data. Encryption at rest is **[open]**: a policy per store |
| Supply chain | Dependencies are minimal, pinned by a lockfile, audited in CI, and licence-checked for compatibility with Apache 2.0 |
| The public repository leaks a site | No site name, address, path, account or token anywhere; examples use an invented network |

**Client authentication.** A browser session, the MCP server and the CLI are clients like the rest. Local clients use the operating system's own identity (a local socket owned by the daemon's
user). Remote clients, such as a scheduler's preparation step, authenticate with a public-key scheme whose verifiers
are in configuration. The mechanism is **[open]**. The constraint is fixed: no shared secret in configuration or state.

**Who is a person.** The channel that answers a `confirm` is authenticated as a person's. How is **[open]**. The
constraint is fixed: an answer that cannot be tied to a person is treated as no answer.

### 10.3 Performance

Performance requirements are about **not slowing the lab down** and **not being slower than doing it by hand**.

| Concern | Requirement | Design |
|---|---|---|
| Sweep cost | Proportional to what changed, not to what exists | Change detection by size and modification time; manifests; sampled signatures; hashing at the location; full hashes only where the chain needs them (6.2) |
| Observation of a large location | Bounded memory; streamed (a later story) | In the first release one location's observation is held in memory whole, as one complete-or-error value (A4); the probe frames records and the daemon checks the trailer before recording. Streaming, so that memory is bounded by a page of records and not by the location, is a later story; no file-count cap is set in its place |
| `prepare` latency | When assets are in place, answers with no input or output. Its budget is a number set from the first site's measurement of fetching by hand | Fast path (7.10), checked by a test (section 12) |
| Transfers | Use the link, not one encrypted stream | Parallel streams per large file; direct routes where possible; per-route caps (7.11) |
| Competition with experiments | Gardener never degrades a running job | One writer per location, caps on streams and on removals per run, low priority for byte-level work, no in-place rewrite by default |
| State size | Grows with change, not with sweeps | One summary event per observation that changes nothing, and one for a location's first look (6.1). Growth is to be measured at the first site |
| Reclaim | Seconds to rank, from the state alone | Ranking is over the state and needs no input or output |
| Dashboard and MCP reads | Do not slow a sweep or a job's `prepare` | Read paths use the state's readers and never the writer; results are paginated and bounded |

**Design envelope.** One site: a handful to tens of locations; no multi-site. The number of files per location and of
assets per site is to be measured from the first site's observation before sizing; it is not assumed here.

### 10.4 Reliability and availability

- **The daemon is not on the data path of a running job.** If it is down, jobs already running are unaffected and nothing
  is changed. Whether a job whose `prepare` cannot reach the daemon waits, fails or proceeds is **[open]**.
- **Crash consistency.** One transaction per state change and event; staged names; idempotent steps (A9).
- **Absence is normal.** A sleeping machine makes its copies `stale`; it is not an error (A12).
- **Restore.** Losing the state file costs the next sweep nothing it cannot rebuild from observation, and costs history;
  so the state file is protected as an original, and each bundle carries its project's provenance.

### 10.5 Observability and operability

- **Events are the interface.** The notifier, the report, the metrics and the history are views over events.
- **Measurements** (core): the unattributed total, unprotected originals, location fill against watermarks, proposals
  pending, space freed against promised, verification failures, sweep duration and last success, canary result.
  **Rules for them:** one prefix for all; a name says what it measures and its unit; labels are drawn only from
  **bounded** sets (location, kind, class, project, action, result), never a file, a path or an asset version, so the
  number of series is bounded by the lab, not by its data; which label sets are exposed is policy, since a project's name
  can be sensitive.
- **Exposure** (an extension): `gardener-metrics-prometheus` serves them in the Prometheus text format on its own
  endpoint, bound to an interface the site configures and read-only, so scraping can never reach a capability. Rendering
  is from the state's readers and never blocks the writer. Pushing, or another format, is another extension.
- **Alerting** is the site's: a rule over these measurements, such as "a location above its high watermark for longer than a
  period", or "no successful sweep within a period". Examples ship for the invented network.
- **Diagnostic output** is structured and carries no secret. It is not the events.
- **Health.** A canary: a small synthetic asset in a scratch area of each location, taken through the whole chain on
  every sweep; if it fails, nothing else runs.
- **Dry run everywhere.** `check-config`, the `shadow` and `propose` modes, and a simulator, so a person sees an effect before it
  happens.
- **Modes.** Each action has a mode: `off`, `shadow`, `propose`, `apply` (section 13).

### 10.6 Portability and evolution

- **Platforms.** The daemon runs on one Linux or macOS controller. The probe is built per platform the first site needs
  (Linux servers, arm64 appliances, macOS); the list is a fact about the site (section 14).
- **Compatibility.** The state schema, the bundle format, the probe protocol and the configuration schema are each
  versioned. A bundle written today must be readable and verifiable with ordinary tools for as long as it is kept.
  The API grows by addition.
- **Dependencies.** Minimal; an outside system is reached through one adapter, so replacing it touches one crate.

## 11. Technical policy for story designs

Every story's design is written inside these rules, so that independently written designs agree. A design that must
break one amends this page first.

1. **Name the components.** A design states which components of section 5.2 it changes, and which interfaces of 5.3 it
   introduces or changes. Each interface has one owner story (`traceability.md`).
2. **One crate per outside system.** A new adapter or output extension is a new crate behind an existing trait. Core imports no adapter and names no outside system (A11). A host is a deployment example, never a dependency.
3. **Effects through capabilities only** (A2). A step is handed the capabilities its action needs and nothing wider.
4. **Observations are complete or errors** (A4, A12). No interface returns partial data as if it were whole.
5. **Every state change records an event in the same transaction** (6.1). A design lists the events it adds.
6. **Idempotent, re-checking steps** (A9). A design states what a repeated or interrupted step does.
7. **No numbers in code** (A10). A design lists the policy keys it needs and their owners; the numbers are in
   section 14 or the site's configuration.
8. **No clock, no network and no filesystem in the plan function or the ranker** (A1).
9. **No secret and no site fact** in code, tests, examples or messages.
10. **Errors are typed and reach the person with a reason.** "Not yet" and every refusal carry what would change them.
11. **Tests at the lowest layer that can show the property**, first, and every incident becomes a named test
    (section 12).
12. **Compatible by default.** A change to a versioned schema, format or protocol is additive or comes with a migration and
    a version bump. A breaking change is an amendment here.
13. **A user-visible output states its evidence.** A proposal, a report line and a history answer say what they rest on.
14. **Surface parity.** A story that changes the API says what changes on the CLI, the dashboard and the MCP server, or why it does not. A capability never exists on one surface alone.
15. **Unsafe code is forbidden in core.** Where an adapter needs it, it is isolated, justified in its design and tested.

## 12. Testing architecture

No safety property depends on someone remembering it. Cheapest layer first.

| Layer | What it proves | Cannot prove |
|---|---|---|
| 1. Plan and reclaim properties | Over generated worlds: no `retire` without a verified other copy; planning twice gives one plan; an unobserved location yields no conclusion; no original ends under-copied without a proposal; no step lacks a reason; no reclaim proposal touches a live claim or an under-copied original; no lossy step for an original, or before the summary is verified registered | that the world was observed truthfully |
| 2. Simulated fleet with faults | The executor and the safety protocol against in-memory locations that can be unreachable, report success for everything, truncate output, flip a bit, fill up, change between plan and run, carry a name that lies, drop a transfer halfway, keep snapshots so a removal frees nothing, crash mid-encode, have a database written while it is snapshotted, or offer a network filesystem to a database | real disks, ssh, clocks |
| 3. Adapter contract suites | Each suite is owned by the first story that implements its trait. One suite for every `Observe`, `Write`, `Remove`, `Transport`, `Transform` and `Snapshot` implementation. Lossless: decode of encode equals the input, and a corrupt encoding is detected. Snapshot: a restored snapshot passes the engine's integrity check and its row counts match the source | platforms the suite is not run on |
| 4. Real transport in a container | The ssh adapter and the probe over a real `sshd`, with the layer 2 faults applied for real. The host contract: a stop signal mid-step leaves only a staged name, a second instance refuses to start, readiness is false until the state is migrated and locked | the first site's own machines |
| 5. Scenario tests on an invented network | The lifecycle end to end, driven through the API and again through each surface (a browser test of the dashboard; an MCP client test of the tools, including that no tool confirms or removes), including an archive round trip (archive, destroy the working data, restore, byte-identical), a fleet filled past its watermark yielding a ranked batch, a bundle verifying with coreutils alone, and a database's lifecycle | policy numbers a real site would choose |
| 6. Site rehearsal | The site's real configuration against a simulated fleet built from a real observation, so the site sees what its policy would do before a byte moves | that the network matches tomorrow |
| 7. Canary | A synthetic asset taken through the whole chain on every sweep in production | nothing: it checks the others |

Rules:

- Every incident becomes a named test: a store holding a folder without a manifest; a machine whose remote shell loses
  exit codes; a folder that looks finished and is a live pack; the same name with different content; a copy in progress
  when the sweep read it; a removal that freed nothing.
- A metrics extension has a contract test that the series count is bounded by the lab (locations, kinds, projects), not by the number of files, and that the endpoint exposes no capability.
- Test data is invented. Real observations stay in the site's repository, used only by layer 6 there.
- Time is injected; there is no `sleep` in a test.
- The `prepare` fast path has a latency-budget test against the simulated fleet.
- A defect found anywhere gets a test in the lowest layer that can reproduce it, before the fix.

## 13. Adoption and migration

A site's existing scripts fall into four groups: those that move or remove asset bytes (replaced by the actions); those
that observe assets or projects (replaced by the sweep and the report after a parity period); those that stage a job's
inputs (replaced by `prepare` as the same preparation step); and everything else, which stays in the site's repository.
Sorting them honestly is the first migration job, and most will be in the last group.

Policy, per action and not per script:

1. **One owner per action at any time.** The site's configuration has a `mode` per action: `off`, `shadow`, `propose`,
   `apply`, and for actions that remove bytes also `quarantine` (the copy is renamed into a quarantine folder and not
   deleted), which sits between `propose` and `apply`. The rollout rings of `baseline.md` section 8 say when each is used.
2. **Shadow, then propose, then apply.** In `shadow`, Gardener records what it would do and the site compares it with what
   its script did. Every difference is a defect in one of them.
3. **Read what exists, do not reorganise it.** A store's existing layout and manifests are read as they are; `adopt` gives
   a copy found in a store an identity in the state without moving a file; a copy found elsewhere is adopted the same way and
   `protect` then adds the store copy. Existing projects are adopted by proposal from observation (A8).
4. **Shim the old command line** so people and AI agents that know it are not broken. When nobody has called a shim for an
   agreed period, it goes.
5. **Parity before deletion.** A script is deleted only after its replacement has run in `propose` through real cases, the
   site's rehearsal passes, and its tests are ported to the nearest layer here.
6. **Rollback is a mode change.** Writes only add until removals are enabled, and removals wait for a person.
7. **After removals are enabled, anything else that moves assets is a defect** (`baseline.md` section 11). The site
   enforces it by deleting the old ways.

**Ring exits.** A site moves to the next ring (`baseline.md` section 8) only when the exit below has been met and recorded.
Each exit has zero tolerance for loss-causing discrepancies, and requires coverage: every named case seen at least once.
The counts are the owner's starting values, with no data behind them, and the owner's to change.

| Exit | Condition |
|---|---|
| Ring 0 to 1 | Every property and fault test passes. A check on the build shows no `Write` or `Remove` capability is linked into the read-only build |
| Ring 1 to 2 | At least **7** consecutive real sweeps, spanning every platform and including a sleeping machine and an absent one. Every difference from the site's own count is explained as an error in that count or a defect in Gardener, and closed. No sweep ended partial without a visible failure |
| Ring 2 to 3 | Synthetic writes across every route, each verified by both verifiers. A daemon killed mid-write on a real machine leaves only a staged name. A full disk fails safely. Nothing overwritten, nothing torn visible |
| Ring 3 to 4 | The guard refuses, for real, each bad case: a link, a file held open, a recently written file, a copy with no other verified copy, an approval whose evidence changed. On a filesystem that keeps snapshots, the space freed is measured against what was promised. A listing of everything else in the managed root is identical before and after |
| Ring 4 to 5 | A quarantine period of **30** days with no restore the owner wanted and no unexplained failure from a missing file, and at least the first **20** quarantined copies reviewed by the owner |

Data at risk now does not wait: originals that exist on one machine are protected by the site's existing means the day
they are found, not the day `protect` ships.

## 14. Open questions and numbers

Questions:

- **Probe build and trust:** artifacts pinned by hash in configuration. Who signs them, and is the build reproducible?
- **Client authentication** for remote clients, and **how an answer is tied to a person** (section 10.2).
- **Encryption at rest** for bundles and the state file: per store, by policy?
- **Whether a job whose `prepare` cannot reach the daemon** waits, fails or proceeds.
- **Hosting by a scheduler.** The scheduler's behaviour on restart, drain and stop for the version in use, which the Nomad host extension must check before it is built (9.1).
- **The dashboard and the MCP server:** how a person and an AI agent authenticate; which tools and pages are in the first release; whether the MCP server needs an HTTP transport as well as standard input and output.
- **Which platforms the probe must run on:** a fact about the first site, to be asked of the session that looks after it.
- **The size of the state at the first site:** the number of files per location and of assets, and the event table's
  growth, measured before sizing.
- **Reading a store's existing layout:** configuration of the model kind, or a second kind?
- **Job outputs:** a job's save step is a produced asset belonging to a project, or a file the job owns? Probably the
  former; confirm with the site.
- **Which grouping heuristic** proposes projects well enough to confirm in one reading (7.3). The first heuristic (story
  75) proposes one project per folder directly under a managed root, with the same name across locations; the owner
  judges the grain after the first real sweep.
- **How a job file declares its assets and project** so that it stays readable and portable.
- **Relations in retirement:** may a base model go while its fine-tune stays?
- **Databases:** whether lakes and bare git repositories share the concept; how an engine is told apart beyond the file
  header (SQLite first); how snapshot cadence is expressed in policy.
- The rest of `baseline.md` section 10 stands.

Numbers this design needs and does not invent. They are site policy, supplied by the owner or by the session that looks
after the site, and some need real data: the watermarks per location; each project's budget; the idle period before a
pause is proposed; the recoverability windows; how much summarised text counts as an acceptable replacement for logs
(needs a sample of real logs); the number of sweeps that counts as parity; the period before a shim is deleted; the
`prepare` latency budget; the ring-exit counts of section 13 (7 sweeps, 30 days, 20 copies); the cap on streams per route and on bytes removed per run; every new policy key a story's configuration adds (its owner is the site); the algorithm constants carried in each signature, which are not site policy: the sampling block size, the sample count and the display bounds (set in the story that owns the algorithm, and listed here when it does); how recently a copy must have been
observed for the `prepare` fast path; the interval between sweeps and between scheduled re-verifications; per-client
limits.

**Algorithm constants.** These numbers are not site policy and are never read from configuration. Each is fixed in the
story that owns the algorithm, named in one module, and carried in what the algorithm produces, so a change is a new scheme
and never a misreading of old data. Each is listed here with the story that owns it; a story that adds one adds it here in
the same commit.

| Constant | Carried in | Owner story | Value |
|---|---|---|---|
| Sampling block length (bytes read per sampled block) | every sampled signature, as its scheme version | 71 (slice 5, `gardener-identity`, sample module) | named in the story, not yet given a value: the owner sets it before the first signature is stored |
| Sample count (sampled points per file, including the first and last block) | every sampled signature, as its scheme version | 71 (slice 5, `gardener-identity`, sample module) | as above |
| Protocol version, frame tags, maximum frame length, length of quoted bytes in a refusal | the probe's framed protocol header | 70 (slice 4, `gardener-probe-proto`) | named in the story, not yet given a value |
| Maximum length of inline content | the probe's framed protocol (its version is bumped when inline content is added) | 71 (slice 5, `gardener-probe-proto`) | named in the story, not yet given a value |
| Listing format version token and field limits | every comparison listing, as its format version | 70 (slice 4, `gardener-compare`) | named in the story, not yet given a value |
| Version label length (characters of the listing hash in a model's version label) | every model asset's version label | 71 (slice 5, `gardener-kind-model`) | named in the story, not yet given a value |
| Display bound (characters of a name shown before it folds) | none (the dashboard's assets only) | 73 (slice 7, `gardener-dashboard`; was story 12) | named in the story, not yet given a value |
| API versions (`API_VERSION_CURRENT`, `API_VERSIONS_SERVED`), channel folder suffix (`SOCKET_DIR_SUFFIX`), the value of `ExitStatus::Unavailable`, request head and body bounds (`MAX_REQUEST_HEAD_LEN`, `MAX_REQUEST_BODY_LEN`), diagnostic reason bound (`DIAGNOSTIC_REASON_MAX_LEN`), listen entry bound (`LISTEN_ENTRY_MAX_LEN`) | the API's version label and every reply; the daemon's channel folder name; the CLI's exit status | 73 (slice 7, `gardener-api`, `gardener-runtime`, `gardener-cli`) | named in the story, not yet given a value |
| Toolset version (`TOOLSET_VERSION`), name-filter length (`NAME_FILTER_MAX_LEN`), argument length (`ARGUMENT_MAX_LEN`), lab text bound (`LAB_TEXT_MAX_LEN`), input message bound (`INPUT_MESSAGE_MAX_LEN`), protocol revisions supported (`MCP_PROTOCOL_REVISIONS`, the published revisions chosen at implementation) | every tool description, handshake and result; the tools' input schemas; every labelled lab text | 74 (slice 8, `gardener-mcp`) | named in the story, not yet given a value |
| Project identifier and name length (`PROJECT_ID_MAX_LEN`) | every project identifier and name | 75 (slice 9, `gardener-core`, project model) | named in the story, not yet given a value: the owner sets it before the first project is adopted |
| Synthetic content scheme (how a synthetic asset's bytes follow from its recipe) | every synthetic recipe, as its scheme version | 67 (slice 1, `gardener-core`, synthetic module) | scheme version 1: the published splitmix64 generator from the recipe's seed, its output taken little-endian and cut to the recipe's size; the generator's constants are the published algorithm's own |

**Policy keys added by the slices.** Each value is the site's, with no default in code. Registered by story 69 (slice 3)
for the removal chain of stories 67 and 68: `retire.grace_period`, `removal.window.last_regenerable`, `removal.enabled`,
`removal.max_bytes_per_run`, `removal.max_removals_per_run`, `removal.recent_write_period`, `state.busy_timeout`.
Registered by story 70 (slice 4) for the read-only observation of real locations: `observation.timeout` (duration, site
or location), `location.watermark.high` and `location.watermark.low` (each a used share of physical capacity, site or
location, optional: a location without them has no verdict), `listing.page_limit` (count: the size of one page of a
listing the command line prints), `ring.exit.consecutive_sweeps` (count, optional; the owner's starting value is the
count of section 13). Registered by story 71 (slice 5) for recognition, classes and advisory reclaim:
`idle.read_period` (duration, site or location), `protection.original.min_copies` (count),
`protection.original.required_roles` (list of location roles), `reclaim.order` (list of reclaim tiers),
`reclaim.comparison_window` (duration). Registered by story 73 (slice 7) for the daemon and the API: `sweep.interval` (duration), `api.request_timeout` (duration), `api.concurrent_requests_max` (count, at least one); each is optional at `check-config` (a warning names it) and required by the daemon; the setting `[api] listen` (entries `loopback` or an interface name, never an address; none means no network listener); and `listing.page_limit` (story 70) is also the API's page size cap, so there is no separate API page key. Stories 74 (slice 8) and 75 (slice 9) add no policy key. Story 72 (slice 6) adds no policy key: synthetic writes and the removal chain
on real filesystems use the keys above.
