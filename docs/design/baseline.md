# Gardener: product vision and baseline

Status: baseline, written before any code. Section 1 is the product vision: who Gardener is for, the problems it
exists to solve, who and what takes part, and the service blueprint that walks the whole lifecycle. Sections 2 onward
fix the vocabulary and the boundaries. Everything marked **[open]** is a question for the people building it, not a
decision. `architecture.md` is the proposal for how it is built.

## 1. Product vision

### 1.1 The vision

**Responsibility, in one sentence: make sure the right assets are in the right place for jobs, and nowhere else for
longer than they are needed.**

A small lab runs experiments all the time, on a handful of mixed machines and a shared store. The experiments need
large things (model weights, datasets, container images, benchmark databases) and produce more. Projects start, stall
for weeks waiting on a person, resume, and end. Today the lab's disks are managed by memory, habit and an occasional
crisis. Gardener is the gardener of that lab's data: it knows what is planted where, plants what a project needs where
it will be used, lets nothing sit unclaimed longer than policy allows, clears what is finished, and asks before it pulls
up anything that cannot grow back.

What it promises, in words a person can test:

1. **The right place.** A job starts with its assets present and verified, or is told why not, and never finds a
   half-copied file.
2. **Nowhere else, for longer than needed.** No copy outlives its use unseen, and room is made *before* a disk is full.
3. **Nothing irreplaceable is lost.** An original always has the copies its policy requires, and the report says when it
   does not.
4. **Nothing is removed unseen.** Removing bytes waits for a person, unless a policy that person wrote says otherwise,
   and is the last step of a verified chain.
5. **The past can be asked about.** "What were the results for X?" and "which version of Y did Z use, and when?" are
   one question each, and the answer outlives the bytes.
6. **One reading per decision.** A person is asked rarely, in batches, with the evidence on the page. Silence means
   "do nothing".

Gardener controls the **data** on the lab's machines, not the machines. Which machine runs a job, and when, stays with
the scheduler; the boundary is section 11. It is not a backup system (it keeps one promise: an original has the copies
policy requires), not a monitoring system, and not an interpreter of results.

The first customer is a home lab with seven machines of four kinds and a storage appliance (section 9). Its
configuration lives in its own private repository; this one works in concepts, and every example below is invented.

### 1.2 The problems

Six problems, from the owner's statement of the need and the first site's survey (section 9). Each has an identifier,
and every feature and every story is traced to at least one (`CLAUDE.md`, Coherence). A feature that serves none of them
is not in scope.

The examples are **illustrative**: invented scenarios of the kind the first site met, with invented numbers. None of the
numbers is a default or a recommendation; thresholds are policy and belong to a site (rule 6, section 4).

#### P1. Disk fills with data nobody can safely remove

*What goes wrong.* Disk space is the main headache. The things that fill it (weights, datasets, checkpoints, logs,
image layers) are large, and each is somebody's maybe-still-needed.

- A training run dies at step 40,000 because the scratch disk filled. The three largest folders on it are model
  directories nobody can say are finished.
- On a Friday afternoon someone runs a disk-usage listing: 1.1 TiB under `models/`. Half of it belongs to a service
  that has been running for months from a folder that looks like an old download. Deleting the wrong folder takes the
  service down, so the cleanup is abandoned and a bigger disk is ordered.
- The same quantised model sits in the shared store, in a tool's download cache, in a per-install folder and in a
  project directory: four copies, under four names, none linked to another.
- Space is plentiful on five machines and absent on the sixth, the one with the best GPU. Free space elsewhere is of
  no use to the next job.
- Two hundred gigabytes are deleted and the disk shows no change, because a filesystem snapshot still holds the bytes.
  The person concludes the cleanup "didn't work" and stops trusting the numbers.
- A disk is *physically* full while the listing of file sizes says it is not, because the files are compressed and the
  listing counts what they would be uncompressed.

*Why it stays broken.* Removing is the risky act, and nothing records what is safe to remove. Each cleanup is an
investigation, done at a crisis, from a list that can be wrong.

*What good looks like.* Headroom is a standing property. A ranked, safe list of reclaimable bytes always exists, each
item with the evidence that makes it safe (another verified copy, no live claim). Removing is a decision, not an
investigation. *How we would know:* no run has failed for lack of space that a policy could have prevented; a person
spends minutes, not an afternoon, on a cleanup.

#### P2. No byte has an owner

*What goes wrong.* Nothing links a byte to the work that made or uses it, so no byte can be removed with confidence or
traced afterwards.

- A 40 GiB directory called `final2` sits in a home folder. The person who made it moved to another project in the
  spring. Nobody knows whether anything reads it.
- The same dataset has been downloaded into three project folders. Each project believes it owns its copy, and none
  knows another exists.
- A notebook wrote 300 GiB of checkpoints to a scratch path. Whether the project that wrote them is alive can only be
  answered by asking its author.
- A tool's cache directory holds the weights for four projects. Which project would miss which file?
- On four of the first site's seven machines, most model files had never been through the store at all.

*Why it stays broken.* Ownership is a fact that lives in people's heads and goes when attention moves. Asking people to
declare ownership up front fails the first time a person is busy.

*What good looks like.* Every byte belongs to a project or is visibly **unattributed**. Gardener *proposes* projects
from what it observes (folder layout, job names, claims) and a person confirms. The unattributed total is the headline
number of every report, and it falls. *How we would know:* the headline falls week on week, and a person can answer
"whose is this?" for any file in one command.

#### P3. Projects pause and finish with no ending

*What goes wrong.* Work stalls for weeks on a person's capacity or feedback, and finishes without a close.

- A project is waiting on a collaborator's comments. Its 600 GiB workspace sits on the fastest disk for six weeks, and
  the next project cannot start.
- Resuming, three months later, takes a day: which models, which dataset version, which machine? Then the dataset turns
  out to have changed upstream, and the earlier results can no longer be reproduced from what is now on disk.
- A project finishes. The results are in a notebook, the raw outputs in a folder, fifty checkpoints in another. "Archived"
  means someone copied a folder to the store under a name nobody can search.
- A finished project's fifty checkpoints are all kept, because nobody can say which one was the result, or deletes all
  of them, including the one that was.
- A project is abandoned without anyone saying so. Its data is indistinguishable from a project that is merely quiet.

*Why it stays broken.* Pausing, finishing and resuming have no names, so nobody is ever asked to do them. The default
is to leave everything in place, forever.

*What good looks like.* **Pause, finish, archive and resume** are named transitions, each a short proposal with its
effects stated. A finished project leaves a self-describing record of what it used, what it produced and where it all
is. Resuming is one step, and says what has changed since. *How we would know:* a paused project holds no cache it does
not need; a finished project has a verified bundle; resuming needs no detective work.

#### P4. Irreplaceable outputs sit on one machine

*What goes wrong.* The most valuable bytes are the ones made here, and they are the least protected.

- A week-long fine-tune lives only on the machine that trained it. The nightly backup skipped that machine because it
  was asleep, and nobody noticed.
- A merged model is made from two bases. The recipe is in a shell history that has since rotated.
- A hand-curated dataset sits in one person's home directory.
- The "backup" of a model made on site is a copy into another folder on the same disk.
- An analytics database is backed up by copying its file while a service is writing to it. The copy is torn, and the
  problem is found at the restore.
- A database is placed on a network share to "save space", and its engine silently corrupts it under concurrent use.
- The store's folder for originals is empty, while fine-tunes and checkpoints made on site exist only where they were
  made, some newer than the last backup of those machines (first site).

*Why it stays broken.* Nothing tells an original from a download, so everything gets the same (low) care, or none.

*What good looks like.* Every asset has a class by cost of loss: `refetchable`, `regenerable` or `original`. An original
never has fewer verified copies, in fewer roles, than policy says, and the report says when it does. A database is
protected by the engine's own snapshot, never by copying a live file. *How we would know:* an unprotected-originals
count that is zero, or visibly the headline.

#### P5. History is gone

*What goes wrong.* The two questions the lab most needs answered cannot be.

- "Which model did the March run use?" is answered by reading file modification times and hoping.
- A reviewer asks which dataset version a published result used. The team has pulled from upstream twice since, into the
  same folder name.
- A result cannot be reproduced because the model it used has since been replaced, in place, by a newer revision under
  the same name.
- "What were the results for project X?" The answer is in four places, and one of them is a machine that has been
  rebuilt.
- An AI agent is asked to summarise last quarter's work. There is nothing to read but directory listings.
- A copy was removed last month. Nobody can say who agreed, or what evidence they had.

*Why it stays broken.* Assets are fetched by hand and nothing records use. A changed asset overwrites the old one under
the same name, so even correct records would point at the wrong bytes.

*What good looks like.* An asset is immutable and identified by content; a change is a new version. Use is recorded as a
claim with times. Both questions are one command, answered from a record that outlives the bytes, in a form a person or
an AI agent can read. *How we would know:* both questions are answerable for any project that went through `prepare`,
and the answer says plainly where it is only "last seen at" rather than "used".

#### P6. A person's attention is the scarcest resource

*What goes wrong.* A tool that asks too much, or too vaguely, is switched off or ignored.

- A sound written policy fails because following it is slower than ignoring it. The first site had one.
- Forty proposals arrive at nine in the morning, each needing an investigation, so the person approves all of them or
  none.
- A prompt arrives at midnight for something that could wait until Monday.
- A confirmation says "delete 12 files?" with no evidence, so the person goes and looks, and the tool has saved no time.
- An approval given on Monday is acted on on Thursday, after the situation it was given for has changed.

*Why it stays broken.* Tools are designed for the happy path of automation, or for the safety of asking about everything.

*What good looks like.* Decisions arrive batched and each can be decided in one reading, with the evidence, the effect
and what it frees. Silence means "do nothing". The happy path (a job asks, a job gets) is faster than hand-copying. An
approval is bound to the evidence it was given on, and is void if the evidence changes. *How we would know:* the
proportion of proposals decided in one reading, and the number of proposals per week, both stay in a range the owner
sets.

### 1.3 Who and what takes part

An **actor** is anyone or anything that does something in a journey: a person, a scheduler, a machine and its operating
system, an outside service, an AI agent, or Gardener itself. Naming them matters because each needs something different
from the same lifecycle, and because three of them are not people.

| Actor | Kind | What it wants | How it takes part | Gardener never |
|---|---|---|---|---|
| **Owner** | person | Disks that do not fill, nothing lost, few and clear decisions | Writes policy; confirms or objects to proposals; reads the report. In a small lab, often the same person as the researcher | asks without evidence, or acts on silence where a person is required |
| **Researcher** | person | Assets there when a job starts; results that can be found later | Starts, pauses, resumes and finishes projects; declares results; asks history | makes them declare ownership in advance, or move their files by hand |
| **Scheduler** | service | Assets ready before a job's main task, a clear "not yet" if not | Turns jobs into claims; calls `prepare` and `release`; may ask where an asset already is | decides which machine runs a job |
| **Job** | program | Its inputs, a place to write, an honest failure | Calls `prepare`; reads assets; writes outputs and declares results; ends, or dies | needs to know a path in advance, or to care where a copy lives |
| **Machine** and its **operating system** | system | (passive) | Holds copies; reports its free space, filesystem type and files; sleeps, reboots, fills up, snapshots. It is observed through a short-lived probe | is changed except through a capability the plan was given; trusts what a machine says without reading it back |
| **Outside source** | service | (passive) | A model publisher, a container registry, a dataset host: where `refetchable` assets come from | uploads to one, or treats it as a store |
| **Store** and **offsite** | location | (passive) | Authoritative, durable holders of copies, bundles and the state file's own backup | treats a cache as one |
| **Notifier channel** | service | Delivering a proposal and taking an answer | Chat, email or a pager: how the owner is reached and answers | stores a credential; relies on the answer's arriving |
| **AI agent** | software | The same as a researcher, in machine-readable form | Three roles (below), through the MCP server or the API | confirms a removal |
| **Gardener** | software | The lab's data in order | Observes, plans, proposes, acts when allowed, records | allocates compute, holds a secret, or acts on a claim it was not given |

An AI agent can take three roles, each already served by an interface that exists for a person:

- **As a researcher.** It runs experiments: calls `prepare` and `release`, declares results, and asks history. It needs
  answers a program can act on: paths, or "not yet" with a reason and what would change it.
- **As an assistant to the owner.** It reads proposals, checks their evidence, and prepares a recommendation. It may
  **object** (an objection only holds an action) but it never **confirms** one. A confirmation is a person's. This
  follows from the approval level `confirm`, which waits for a person (section 2). Whether a person may delegate
  `announce`-level answers to an AI agent is **[open]**.
- **As the author of a summary.** A job that reads a finished project's exhaust and writes a summary. Gardener
  registers the result as a derived asset flagged `lossy`, with the tool, model version and prompt recorded (journey 6).

Every actor that is not a person speaks to Gardener through the same few interfaces: `prepare`, `release`, `where`, the
state read for history, and the observation of locations (section 11).

#### The surfaces

A person or an AI agent meets Gardener through one of four surfaces. They are **views of one interface**: a thing that
can be done on one is done by the same rules on the others, and none can do what the interface does not allow.

| Surface | For | What it is for |
|---|---|---|
| **Web dashboard** | owner, researcher | Seeing the state of the system at a glance, and answering proposals. Read-mostly |
| **MCP server** | AI agents | Working with Gardener as tools and resources: `prepare`, `release`, `where`, history, the report, proposals, objecting. Nothing that confirms or removes |
| **CLI** | owner, researcher, scripts | The same, from a terminal, and the commands that need no daemon (checking configuration, planning, simulating) |
| **HTTP API** | schedulers, jobs, the other surfaces | The one interface the others are clients of |

The **web dashboard** shows, from the state and nothing else: the headline (the unattributed total, unprotected originals,
locations against their watermarks); every project and its lifecycle state, workspace and budget; the proposals waiting,
each with its evidence, effect and what it frees; earmarked copies and their windows; the sweep's health, including
locations that are stale or unreachable; and the events, as a timeline per project, asset or location. It answers the
history questions of J9. Once a person can be authenticated (`architecture.md` section 10.2) they can answer a proposal from it,
by the same path as any notifier. Until then it is view-only and answers go through the CLI, as the person, by the
operating system's own identity. It is the place where the question "what is the state of the lab?" is answered in one
look.

The **MCP server** gives an AI agent every capability of its three roles (section 1.3) and no more: it can read, ask,
prepare, release, declare results and object, and it can never confirm or remove. Everything it returns states its
evidence, so an AI agent can act on it or explain it. What a surface returns from the state (names, descriptions, summary
text) is data; an AI agent treats it so.

**Parity.** A capability that is visible to a person on the dashboard is available to an AI agent through the MCP server,
except a person's answers (confirming, stating a class, recording or explaining a comparison, answering about a
project), which only a person makes. A change to the interface is reflected in all four surfaces in the same story,
or the story says why not.

### 1.4 The service blueprint

A **service blueprint** describes a service as journeys, and each journey as steps. For each step it shows what every
actor does, what Gardener **shows** (what an actor can see: a report, a proposal, an answer) and what Gardener **does**
out of sight (observing, planning, copying, verifying, recording). The line between the two is the line of visibility.
It also names what can go wrong, because a blueprint without failure is a brochure.

This blueprint is **high level**. It fixes the order of the lifecycle, who is involved in each step and what the step
promises. User stories carry the detail: the sequence, the conditions and the edge cases of one step or a short run of
steps. A story names the steps it implements by their identifiers (`J3.2`); it may add detail but may not change what a
step means without amending this section first (`CLAUDE.md`, Coherence).

#### The lifecycle at a glance

```
 J1 meet the lab ──► J2 start a project ──► J3 run a job ◄──────────────┐
   (observe,            (provision)              │  │                   │
    attribute)                                   │  └─ J4 pause ──► J5 resume
                                                 ▼
                                      J6 finish and archive

 at any time:  J7 make room (reclaim)   J8 protect what cannot be replaced
               J9 ask about the past    J10 change what the site wants
```

Who takes part in which journey (● acts or decides, ○ is acted on or observed):

| Actor | J1 | J2 | J3 | J4 | J5 | J6 | J7 | J8 | J9 | J10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Owner | ● | ● | | ● | | ● | ● | ● | ● | ● |
| Researcher | ● | ● | ● | ● | ● | ● | | | ● | |
| Scheduler | | | ● | | ● | ● | | | | |
| Job | | | ● | | ● | ● | | | | |
| Machine and operating system | ○ | ○ | ○ | ○ | ○ | ○ | ● | ○ | | ○ |
| Outside source | | ○ | | | ○ | | | | | |
| Store and offsite | ○ | ○ | | ○ | ○ | ○ | ○ | ○ | ○ | ○ |
| Notifier channel | ● | ● | | ● | | ● | ● | ● | | |
| AI agent | | | ● | | ● | ● | | | ● | |

In every step table below, a blank "Shows" cell means the step has no visible part, and **Level** is the approval level
(section 2). Levels marked *policy* are the site's to set. Anything that removes bytes is `confirm` by default, and the
first run of any action at a site is `confirm` whatever the policy says.

#### J1. Meet the lab

*Serves P2, P1, P4, P6. Changes nothing.* The first thing Gardener does is look. Nothing writes before it can observe
(section 8), and this journey alone replaces the manual survey.

| Step | Who | Does | Gardener shows | Gardener does | Level |
|---|---|---|---|---|---|
| J1.1 | Owner | Describes the site in its own configuration: locations and their roles, kinds in use, policies | Errors in the configuration, in one reading, before anything runs | Reads and validates the configuration; refuses one that names no store | n/a |
| J1.2 | Machine and operating system | Each machine answers the probe with its files, free space and filesystem type | | Starts a sweep on its own timer; observes every location read-only; ends each answer with a count and a checksum so a truncated answer is not mistaken for a complete one | automatic |
| J1.3 | Gardener | | | Matches what it finds to known assets; marks the rest `untracked` and `unattributed`; recognises databases by file header; records physical and logical bytes | automatic |
| J1.4 | Owner | Reads the first report, in the dashboard or the CLI | Totals by location; the **unattributed** total as the headline; originals with fewer copies than policy; locations near full | Records an event for each observation | n/a |
| J1.5 | Owner | Confirms, edits or rejects proposed projects | "These 14 folders and 6 job names look like one project: adopt?" with sizes and last activity | Groups bytes into proposed projects; on confirmation, attributes them | confirm |
| J1.6 | Owner | Says which assets are originals (the one thing it cannot observe) | One question per group, not per file | Records the class | confirm |

*Where it goes wrong.* A machine is asleep: its copies become `stale`, never "gone", and the report says so. An answer
arrives without its trailer: the observation is discarded as failed. A machine whose remote shell reports success for
every command, a missing file included, is caught by the same count and checksum.

*Outcome.* Every byte has an owner or is visibly unattributed. The first honest picture of the lab exists.

#### J2. Start a project

*Serves P2, P3, P6.* A project begins: from a proposal found in J1, or declared by a researcher with a template.

| Step | Who | Does | Gardener shows | Gardener does | Level |
|---|---|---|---|---|---|
| J2.1 | Researcher | Says a project begins, from a template: what it needs, what it produces, a disposition per kind of output, a workspace and budget | The template, filled from what was observed where possible | Creates the project as `declared` | policy |
| J2.2 | Gardener | | A dry run: what it would fetch and place, how much space, where, and how long, estimated from measured link speeds; whether the workspace fits the budget | Plans the provisioning as data, without effects | n/a |
| J2.3 | Owner | Approves the plan | The plan, as one proposal | Binds the approval to the evidence the plan was made on | confirm |
| J2.4 | Outside source, store | Supply what is missing | Progress and what is verified so far | `fetch` into a store, once, and `verify` by checksum; `place` into the workspace and `verify` again; writes under a temporary name and renames only after verification | policy |
| J2.5 | Gardener | | "Project ready" with its claims and workspace, or "not yet" with the reason | Creates the claims, marks the project `active`, starts its provenance | automatic |

*Where it goes wrong.* The source is unreachable: the plan says "not yet", names the step, and nothing half-written is
visible. The workspace has no room: Gardener proposes making room (J7) rather than failing the project. The plan was
approved against evidence that has changed: the approval is void and the proposal is made again.

*Outcome.* A workspace with its assets verified in place, claims that will expire, and a record of what version of
everything the project began with.

#### J3. Run a job

*Serves P1, P2, P5.* The job that makes the lab's work: assets meet compute, through Gardener and nothing else.

| Step | Who | Does | Gardener shows | Gardener does | Level |
|---|---|---|---|---|---|
| J3.1 | Researcher or AI agent | Submits a job that names its project and its assets by identity, not path | | | n/a |
| J3.2 | Scheduler | Picks a machine (Gardener has no say); before the main task starts, a preparation step calls `prepare(project, assets, location, until)` | | Creates a claim that always expires | automatic |
| J3.3 | Gardener | | Paths, or "not yet" with the reason and what would change it | Places whatever is missing from a store, verifies, then answers. Answers `where(asset)` if the scheduler asks which locations already hold a copy | automatic |
| J3.4 | Job | Runs; reads the assets; writes outputs into the workspace; declares its results files | | Records `uses` with times | automatic |
| J3.5 | Job or scheduler | The job ends and releases its claims, or dies without releasing | | Registers what the job produced (`produced`); a dead job's claim lapses by expiry | automatic |

*Where it goes wrong.* The job names no project: it is attributed to `unattributed` and told so, never blocked. `prepare`
cannot be satisfied: the preparation step fails with Gardener's reason, so the job fails early and legibly instead of
hanging. A job written before Gardener existed makes no call: Gardener may read the scheduler's job list to create and
release its claims, so that it is still seen. Whether a job may proceed when Gardener itself is unreachable is **[open]**.

*Outcome.* A job never found a half-copied file. Every use is recorded with its version and its time.

#### J4. Pause a project

*Serves P1, P3.* A project is blocked on a person and will be for a while.

| Step | Who | Does | Gardener shows | Gardener does | Level |
|---|---|---|---|---|---|
| J4.1 | Researcher, or Gardener | Says "pause", or Gardener proposes after inactivity (the period is policy; idleness proposes, never decides) | "No claim and no read for N days: pause?" with what stays and what is released | Notices a project with no live claims | announce |
| J4.2 | Owner or researcher | Objects, or lets the delay lapse | | On an objection, holds; on silence after the stated delay, proceeds | announce |
| J4.3 | Gardener | | The paused project's size, and what is now reclaimable | Releases caching claims; makes sure originals have the copies policy requires and verifies them; sets the state to `paused` | policy |

*Where it goes wrong.* An original has fewer copies than required: the pause still happens, but the report says which
original is unprotected and proposes the copy (J8). A claim turns out to be live: the pause is refused with the claim
named.

*Outcome.* A paused project costs only its workspace. Its caches become the first thing reclaim considers (J7).

#### J5. Resume a project

*Serves P3, P5.*

| Step | Who | Does | Gardener shows | Gardener does | Level |
|---|---|---|---|---|---|
| J5.1 | Researcher or job | Says "resume", or a job's `prepare` arrives for a paused project | | Treats the `prepare` as the trigger | automatic |
| J5.2 | Gardener | | What is placed again, and **what changed**: "dataset D has a version 3; this project used version 2; keep 2 or move to 3?" | Places the working set again from a store; verifies; creates claims; never moves a project to a newer version silently | automatic |
| J5.3 | Researcher | Chooses the version | The effect of each choice | Records the choice | policy |

*Where it goes wrong.* The store no longer holds a copy (it was retired): Gardener says so, says where the asset's source
is, and proposes `fetch` again. For a project that was archived, resuming is a restore from its bundle and is `confirm`.

*Outcome.* Resuming needs no detective work, and never changes what a result was made from without saying so.

#### J6. Finish and archive a project

*Serves P3, P4, P5, P1.* The most delicate journey: it ends with removal, so it ends last.

| Step | Who | Does | Gardener shows | Gardener does | Level |
|---|---|---|---|---|---|
| J6.1 | Researcher | Says the project is finished | | Freezes it: no new claims | confirm |
| J6.2 | Gardener, owner | Review dispositions | Each kind of output, its size, and the disposition from the template (`keep`, `archive`, `summarise`, `discard`) | Proposes by class | confirm |
| J6.3 | Gardener | | | Writes the **bundle** to a store, and offsite if policy says: a manifest, the provenance built from events, the declared results as they are; encodes losslessly while copying if policy says; verifies every file by decoding and hashing. **Archiving is complete here** | policy |
| J6.4 | AI agent or job | Optional: reads the exhaust and writes a summary | | Registers the summary as a derived asset flagged `lossy`, with tool, model version and prompt recorded. A failed summary never undoes J6.3 | policy |
| J6.5 | Owner | Decides on retiring the working data | "Frees up to X": refetchable inputs first; originals only after the bundle is verified with the copies policy requires; exhaust marked `summarise` only after the summary is verified present | Earmarks each copy; removes it when its window ends, if the evidence still holds, and the earmark can be lifted before then | confirm |
| J6.6 | Gardener | | What was actually freed | Measures the space freed at the next sweep and records it | automatic |
| J6.7 | Gardener | | "Archived", with where the bundle is | Sets the state to `archived`; keeps every record | automatic |

*Databases.* A live database cannot be archived by copying it. Gardener takes a snapshot through the engine's own
backup facility and checks it by integrity check and row counts. A *final* snapshot needs its writer stopped, which
Gardener **proposes** and never does itself; a person or the scheduler stops it.

*Where it goes wrong.* A file fails verification after being written: the bundle is not complete, nothing is retired, and
the failure is the report. The bundle cannot be written for lack of room: Gardener proposes making room first (J7).
The site's removal window ends and the evidence has changed: the removal does not happen and the proposal is made again.

*Outcome.* A person can read the bundle, and verify it with ordinary tools, without Gardener. History is intact whether or
not the working bytes are.

#### J7. Make room

*Serves P1, P6.* A location is nearly full. This is the journey that, done by hand, ends in a crisis.

| Step | Who | Does | Gardener shows | Gardener does | Level |
|---|---|---|---|---|---|
| J7.1 | Machine and operating system | A location crosses its high watermark (seen at a sweep) or a `prepare` cannot fit | | Notices it | automatic |
| J7.2 | Gardener | | **One ranked batch**: "this location is at 91%; seven proposals free up to 420 GiB, risk low", each item with its evidence | Ranks by policy: copies with another verified copy and no live claim; then exhaust of archived projects; then working data of paused projects once their bundle is verified. Never an original with too few copies, never anything under a live claim | n/a |
| J7.3 | Owner | Approves all, some or none | The batch, approvable whole or per item | Binds each approval to its evidence | confirm |
| J7.4 | Gardener | | | Earmarks, waits out the window, re-checks at the moment of removal, removes, reads back, and stops at the low watermark | confirm |
| J7.5 | Gardener | | What was freed, against what was promised | Measures after each removal; a proposal said "up to" because a snapshot can keep bytes alive | automatic |

*Where it goes wrong.* Nothing safe is left to remove: Gardener says so, and says what would make something safe (a
bundle to verify, a project to pause or finish, more disk). It never lowers its own bar. A removal frees nothing
because of a snapshot: it is recorded, and the next batch accounts for it.

*Outcome.* Headroom comes back by decisions that took one reading each.

#### J8. Protect what cannot be replaced

*Serves P4.* Adds copies; removes none.

| Step | Who | Does | Gardener shows | Gardener does | Level |
|---|---|---|---|---|---|
| J8.1 | Gardener | | An original with fewer verified copies, or in fewer roles, than policy requires, named in the report | Finds it at a sweep | n/a |
| J8.2 | Owner | Allows protection, or leaves it to policy | The copy it would make, and where | Plans `protect` | policy |
| J8.3 | Store and offsite | Receive the copy | | Writes under a temporary name, verifies by reading back, renames; never overwrites | policy |
| J8.4 | Gardener | | "Protected", or why not (offsite unreachable) | Records the event | automatic |

*Databases.* Protection is a snapshot taken inside the probe with the engine's backup facility, then placed like an
asset. A database on a network filesystem is refused for placement, as an observed fact. The state file is itself an
original and is protected here, like any other.

*Outcome.* An original has the copies it should, and the report shows a count of originals that do not.

#### J9. Ask about the past

*Serves P5.* The reason the state outlives the bytes.

| Step | Who | Does | Gardener shows | Gardener does | Level |
|---|---|---|---|---|---|
| J9.1 | Researcher, owner or AI agent | Asks, from the dashboard, the CLI or the MCP server | | | n/a |
| J9.2 | Gardener | | An answer: *where, which version, when, who* | Reads the state and the events; reads nothing from the bytes | n/a |
| J9.3 | Gardener | | Where it is **only** "last seen at", not "used"; where the bytes are now, or when and by whom they were removed and on what evidence | Labels each fact by the evidence it rests on | n/a |

Questions this answers, as a person or an AI agent would ask them:

- What were the results for project X? (the declared results file, and where it is, archive included)
- Which version of the base model did the March fine-tune use, and when?
- Which projects used dataset D version 2?
- Where did project X's outputs go, and which of them are originals?
- What is on machine M that belongs to no project?
- Which originals have fewer copies than policy requires?
- Who approved the removal of this copy, and on what evidence?
- What did the last sweep change?

Gardener answers *where, which version, when, who*. It never answers what a result means.

*Where it goes wrong.* A project ran by hand with no claim: the answer says "last seen at", never "used". History is only
as good as the claims, and the answer says so.

*Outcome.* Both of the owner's questions are one question each.

#### J10. Change what the site wants

*Serves P6, P1.* The lab changes: a machine is added, a policy is tightened, a kind is introduced.

| Step | Who | Does | Gardener shows | Gardener does | Level |
|---|---|---|---|---|---|
| J10.1 | Owner | Edits the site's configuration in its own repository | Validation errors in one reading | Validates | n/a |
| J10.2 | Owner | Asks what would change | A dry run: "with this policy, the next sweep would propose these" | Plans against the new configuration without effects | n/a |
| J10.3 | Owner | Applies it | | Starts using it from the next sweep; the first run of anything new is `confirm` whatever the policy says | confirm |

*Outcome.* A policy is changed with its effect seen first, and a new machine or kind enters the lab observed before it is
acted on.

#### When something goes wrong, at any step

| Situation | What Gardener does | Who is told |
|---|---|---|
| A machine cannot be reached (asleep, off the network) | Marks its copies `stale`. Concludes nothing is gone or safe from silence | The report, with the machine named |
| An observation is incomplete or an answer lies | Discards it as failed (a count and a checksum end every answer) | The report |
| A copy fails verification after being written | Never renames it into place; nothing is retired on the strength of it | The owner, once, with the file |
| Evidence changes between approval and action | Voids the approval and proposes again | The owner |
| A job dies without releasing | The claim lapses by expiry | Nobody; recorded |
| A person does not answer | Nothing happens (except `announce`, after its stated delay) | Nobody |
| The state file is lost | Rebuilds copies from observation; history from the protected copy of the state file and from archive bundles | The owner |
| The disk fills mid-copy | The write fails under its temporary name; nothing half-written is visible | The owner, with a proposal to make room |
| A removal frees less than promised | Records the shortfall and its likely cause | The next batch |
| The daemon is unreachable to a job | **[open]**: whether the job waits, fails or proceeds | |

#### From the blueprint to stories

- A story is an **increment of value**: a vertical slice that runs end to end, one step or a short run of steps of one
  journey, named by identifier and cut as an outcome. It is never one layer (a type, a table, a trait, a surface).
- Its design builds **just enough of each layer** for that slice: the parts of the model, the state, the configuration,
  the adapters and the surfaces the slice uses, and nothing it does not. Layer work is left to the last responsible
  moment and lands in the first story that needs it, which owns it. Early stories therefore carry most of the layer
  work and their order is fixed; later stories mostly widen and can be reordered.
- Its PRD takes the step's **Gardener shows**, **Gardener does** and **where it goes wrong** and makes each an
  acceptance criterion. A failure in this section is as much a requirement as the happy path.
- Its design may add detail but may not change an actor, a level or a promise. If it must, this section is amended first.
- The order of stories is set in Ceetrix. The safety dependencies that cannot be reordered are in section 8. J1 alone is
  a complete, useful product: it replaces the manual survey and changes nothing.
- A story also names the **ring** (section 8) it is proven in. A story may exist to enable a ring (a synthetic asset, a
  second verifier, quarantine) and need implement no journey step. Its acceptance list includes a fault scenario of ring 0.
- A story is demonstrable over the simulator before it is enabled on a real location, through every surface that exists
  when it ships: once the dashboard and the MCP server exist, each later story shows on both.
- A step that no story implements is a gap, and a story that neither implements a step nor enables a ring is out of scope.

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
  destination), `verify`, `adopt` (a copy found outside the system is given an identity; if it is not already in a store, `protect` then adds the store copy), `protect` (an
  original gains the copies policy requires; for a database, by taking snapshots), `retire` (a copy is earmarked for removal, and removed when its window ends, once another verified copy
  exists or a person has confirmed). Every action is idempotent, checks its preconditions when it runs and not only when
  it was planned, and records events. Larger operations are compositions of these, never new primitives: *move* is
  `place`, `verify`, `retire`; *archive* is the project's bundle written and verified, then `retire` of its working data
  (journey J6, and `architecture.md` section 7.8).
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
- **Watermark**: a level of the used share of a location's physical capacity, high or low. Crossing the high one starts
  reclaim; reclaim stops at the low one. Numbers, and the site's policy.
- **Candidate**: a copy that reclaim could retire, listed with its evidence. A candidate is a suggestion until it passes
  the guard.
- **Verified**: a copy whose bytes were read back and matched its asset's identity by a verifier. Rule 12 requires two
  independent verifiers before a copy is the only reason another may be removed.
- **Unverified**: a copy recognised as a copy of a known asset by its size and a sampled signature, and not yet read back
  in full. It is tracked, never proof: it is never counted as a verified copy, and a full check turns it into a verified
  one or leaves it unverified with the evidence.
- **Changing**: a copy still being written: a file of it is held open for writing, or its size or written time moved
  between two looks at it in one sweep or between sweeps. A changing copy is never recognised as complete, never counted as
  a copy of an asset and never proposed for removal; it is looked at again at the next sweep.
- **Difference**: where what policy and claims want and what the copies show disagree. Actions are planned from
  differences.
- **Actor**: anyone or anything that does something in a journey (section 1.3): a person (**owner**, who decides and
  confirms; **researcher**, who does the work, and often the same person), a scheduler, a job, a machine and its operating
  system, an outside source, a notifier channel, an **AI agent**, or Gardener. "AI agent" is always written in full;
  "agent" alone is never used, and Gardener has none (its helper is the probe).
- **Journey** and **step**: a journey is one end-to-end path through the lifecycle (J1 to J10, section 1.4); a step is one
  line of it, named `Jn.m`. Stories are cut from steps. **Service blueprint** is section 1.4 itself.
- **Quarantine**: a folder on the same volume as a copy, to which a retired copy is renamed before its final removal. The
  rename is atomic and reversible until the quarantine is emptied.
- **Synthetic asset**: an asset that Gardener itself created, with content generated from a recipe it recorded, to
  prove its own chain (rings 0, 2 and 3, and the canary). Its class is `regenerable` by construction, and the evidence is
  Gardener's own creation event, which names the recipe and the content identity. It is the only `regenerable` asset that
  rule 13 lets be removed; it is never a person's data, and a copy whose bytes differ from the recorded identity is not
  it.
- **Scratch folder**: a folder at a location, inside its managed root and on the same volume as the location's data,
  where Gardener writes synthetic assets (rings 2 and 3, and the canary) and nothing else. Its default name is
  `.gardener-scratch` at the root of the managed root; a site may name another. Only synthetic assets are written
  there, and nothing outside it is written by a synthetic write.
- **Reachability**: whether a location can be observed now. "Online" and "offline" mean this and nothing else (a
  sleeping laptop is offline). They are never used for whether data can be used in place or must be staged first, and
  the model uses no temperature words (hot, cold) for that either: the `store` and `cache` roles carry it.

### States a copy can be in

These are queries over the model, not stored flags, so they cannot drift:

| State | Definition |
|---|---|
| tracked | the copy matches a known asset (verified, or unverified when only its size and sampled signature matched) |
| untracked | bytes at a location that match no known asset |
| claimed | a live claim names this asset at this location |
| idle | tracked, unclaimed, and not read within the policy's period |
| unprotected | an original with fewer verified copies, or in fewer roles, than policy requires |
| stale | not observed by the last sweep that should have seen it |
| changing | still being written: open for writing, or its size or written time moved between looks (see Changing) |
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
person. Each transition is an action with an approval level; the defaults below are proposals, and the first run of any
transition at a site is `confirm` whatever the policy says. Pausing releases caching claims and protects originals;
archiving writes a self-describing bundle to a store, and only then proposes retiring the working data.

| Transition | Trigger | What happens | Default approval |
|---|---|---|---|
| declared to active | a person, a template, or a proposal from observation | create the workspace, set the budget, place what the template names, create claims | confirm |
| active to paused | a person, or a proposal after inactivity | release caching claims, protect originals, keep or compact the workspace | announce |
| paused to active | a person, or a job's `prepare` | place the working set again, verify | automatic |
| active to finished | a person | no new claims expected | confirm |
| finished to archived | follows finished | write and verify the bundle; then propose retiring the working data | confirm |
| archived to active | a person | restore from the bundle, verify | confirm |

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
| `gardener` (daemon, HTTP API, web dashboard, MCP server, CLI) | Runs sweeps on a schedule, serves `prepare` and `release`, serves the state for reading, takes confirmations | Core and the adapters the site's configuration enables |
| Site configuration | Locations and their roles, kinds in use, policies and their numbers, which adapters and how to reach things | One network. **It does not live in this repository** |

State is one SQLite file on the machine that runs the daemon: tables `asset`, `location`, `copy`, `claim`, `relation`,
`event`, `action`, `project`, `database`, and `schema_migration`, which is bookkeeping and not a concept. The `copy` table is rebuilt from observation; nobody types into it. A lost state file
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
11. **Class `refetchable` is evidenced, not declared.** An asset is `refetchable` only when its bytes match the
    publisher's published checksums, where the publisher gives them. Otherwise it stays unclassified and is treated as
    if it were an `original`.
12. **Two independent verifiers agree before any removal.** The probe's own hash, and a separate run of the host's own
    checksum tool over the copy that remains. A defect in one cannot produce a false "verified" alone. A synthetic asset
    has no other copy: for it, the two verify the copy to be removed against the identity recorded when Gardener created
    it, so that nothing but Gardener's own synthetic bytes can be taken for it.
13. **Removal is bounded by what can be lost, at first.** Originals are never removed. Only `refetchable` copies, and
    synthetic assets (glossary), may be, through quarantine, with a small cap on bytes and removals per run, one setting that turns it all off, and claims
    supplied by holds a person sets or by a scheduler's job list. Later releases widen this by amending this rule.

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
| Standalone | the daemon and the CLI with no scheduler: a person or a script calls `prepare` and `release`. A later, optional layer, `gardener-standalone`, is only a **runner**: it takes a project, assets and a command, calls `prepare`, runs the command on the machine it is started on, and releases (claim expiry covers a runner that dies). It is not a scheduler: it does not choose the machine (a person does, with `where` as advice) and does nothing for a job beyond the one it runs. Not part of the first work |

Nothing in `gardener-core` may assume which of the three it is running under. That is the test of the boundary.

## 8. Order of work

The journeys (section 1.4) are what stories are cut from; the order is set below and in Ceetrix.

**The order is set in story creation, in Ceetrix.** This section fixes only what cannot be reordered, because each is a
safety dependency. The themes are cut from the journeys (section 1.4) at story creation.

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

### Rollout rings

Real data is exposed one ring at a time, and each ring can lose less than the next. A site does not enter a ring until
the one before it has run clean. The risk being managed is data loss; platform differences matter only as ways to cause
it.

| Ring | What runs | What can be lost |
|---|---|---|
| 0 | The simulated fleet, with faults: a verification that lies, a wrong class, a torn copy | nothing |
| 1 | The real locations, **read-only**. The build has no `Write` or `Remove` capability. Read-only means no managed or observed folder is changed. The one exception is the probe's own temporary folder, removed afterwards. Gardener's own state is written, and a person's confirmations of projects and classes (J1.5, J1.6) are made from the CLI | nothing, by construction |
| 2 | Writes of **synthetic assets** that Gardener creates, in scratch folders. Writes only add and never overwrite | nothing real |
| 3 | Removal of those synthetic assets on the real filesystems, including a filesystem that keeps snapshots | nothing real |
| 4 | Real data, removal by **quarantine** only: the copy is renamed into a quarantine folder on the same volume. It is reversible at once, and a process that still needs the file fails loudly instead of silently losing it | nothing, while the quarantine is kept |
| 5 | Real data, final removal, only after a quarantine period with no objection | what policy allows |

The exit criteria of each ring, and the owner's starting values for their counts, are in `architecture.md` section 13.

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

- Agentless observation over the access the daemon's host already has, or a small resident helper on each location? The first
  site suggests agentless first.
- What a person sees and how they answer: which channel (the dashboard is one), what a proposal must contain to be decidable in one reading.
- How the dashboard and the MCP server authenticate a person and an AI agent, and which MCP tools exist in the first release.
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
| The measurements Gardener makes of itself and the lab (what they are called, what they count) | Gardener (`gardener-core`) | the monitoring system. Core knows no format and no endpoint |
| Rendering and serving those measurements for one monitoring system (an endpoint and a format) | an **extension** of Gardener, one per system (`gardener-metrics-*`) | core, and every other extension |
| Keeping Gardener running: starting it, restarting it, where it runs | the **host**: a service manager, a scheduler or an operator, through the host contract (`architecture.md` section 9.1) | Gardener. It provides the contract and assumes no particular host |
| Packaging Gardener for a host (files and a one-time apply) | a **host extension** (`gardener-host-*`), deployment tooling beside the daemon | the daemon, which never manages itself |
| What a model is good for, benchmarks, which engine reads which file format | whoever runs those workloads | Gardener. A model is bytes with an identity and relations |
| Backups as a whole | the site | Gardener, except the one promise that an original has the copies its policy requires |

### Extensions and hosts

Gardener runs **standalone**: the daemon, its state, the surfaces (section 1.3) and an inbox for proposals, with no
scheduler, no monitoring system and no orchestrator. Everything else is added around it and none is required:

| Kind | What it does | Examples |
|---|---|---|
| **Adapter** (an extension that Gardener reads from or acts through) | One outside system behind one trait in core | a location over ssh, a model publisher, a scheduler's job list, a notifier channel |
| **Output extension** | Renders what Gardener already knows for an outside system, and takes nothing from it | metrics for a monitoring system |
| **Host extension** | Packages the daemon for one host: renders the host's own files (a unit, a job, manifests) from the site's configuration, checks them against the host contract, and may apply them once. It runs beside the daemon, never inside it, and never supervises it | systemd, Nomad, Kubernetes |

Rules: an extension is optional and chosen by the site's configuration; adding one never changes core; core never names
the system it serves; a monitoring system is never an input to a decision (a removal rests on what Gardener read back,
not on what a metric said). The **host** is where Gardener runs and is the only thing that starts, restarts and stops it; no host is the default, and a site uses any one.

A single outside system can stand in more than one relationship, and each is separate. **Nomad**, for example, is the
**scheduler** (an adapter reading its job list, and a preparation step that calls `prepare`) and may be the **host** (a job
that runs the daemon, packaged by a host extension). Those are two pieces, in two places, that do not know about each other.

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
