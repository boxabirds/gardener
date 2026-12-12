# Gardener

**Keeps the right assets in the right place for your jobs, and nowhere else for longer than they are needed.**

Gardener is for a small network of machines that runs experiments all the time: models, datasets, container images and
benchmark records that are large, expensive to move and easy to forget. It watches where those assets are, works out
what each project needs, and proposes what to place, protect, archive and remove. It does the obvious steps itself and
asks a person before anything that destroys or commits.

> **Status: design stage. Nothing is built yet.** This repository holds the design and the plan. The software will be
> one Rust workspace. Work is tracked in Ceetrix and done on `main`.

## The problem

Without something whose job it is to own them, these things happen. All of them were measured on a real seven-machine
lab (the [baseline](docs/design/baseline.md#12-the-problems) gives each with examples, and the first site's numbers are in
[section 9](docs/design/baseline.md#9-what-the-first-site-showed)):

1. **Disk fills with data nobody can safely remove.** Models fetched straight onto whichever machine needed them,
   the same finished models on three machines at once, and cleaning done by hand at a crisis, from a list that can be
   wrong.
2. **No byte has an owner.** Without an owner nothing is safe to delete, so nothing is.
3. **Projects pause and finish with no ending.** Working data sits for weeks, finished projects are never archived, and
   starting one again is re-provisioning by hand.
4. **Irreplaceable outputs sit on one machine.** Fine-tunes and checkpoints made on site existed in a single place.
5. **History is gone.** "What were the results for X?" and "which version of Y did Z use, and when?" cannot be answered.
6. **A person's attention is the scarcest resource.** A sound written policy failed because following it was slower
   than ignoring it.

Gardener is built against these six. A feature that serves none of them is out of scope.

## The eleven words

The whole model is eleven words, used the same way in code, configuration and documents:

| Word | Meaning |
|---|---|
| **Asset** | A named, versioned, immutable thing with a content identity: a model, a dataset, an image, a lake asset |
| **Kind** | A type of asset, and how its identity, fetching and verification work |
| **Class** | What losing it would cost: `refetchable`, `regenerable`, or `original` |
| **Location** | A place that can hold copies, with a role (store, cache, registry, offsite) and capacity |
| **Copy** | One asset at one location, as last observed |
| **Claim** | A statement that something needs an asset at a location until a time. Always expires |
| **Relation** | An edge between assets: derived-from, requires, part-of, uses, produced |
| **Policy** | A declarative rule over kinds, classes and location roles |
| **Event** | One thing that happened or was decided, with when, who and the evidence. Never edited or deleted |
| **Project** | A piece of work that owns claims and the assets it produces, and has a beginning, a pause, and an end |
| **Database** | Live data with a writer Gardener does not control, such as a SQLite file. It is not an asset: it changes in place and cannot be copied as files, so what Gardener keeps and moves are its *snapshots*, which are assets |

## How it works

```
   people / agents                                  scheduler (Nomad, Kubernetes, or none)
   approve, object, ask history                     jobs become claims;  prepare / release / where
          |                                                      |
    +-----v------------------------------------------------------v-----+
    |  projects   lifecycle: declared, active, paused, finished,       |
    |             archived                                             |
    |  reclaim    a full disk becomes one ranked batch of proposals    |
    |  plan       what policy and claims want, against what is there   |
    |  executor   re-check, act, read back, record events              |
    |  state      assets, copies, claims, projects, events             |
    +-----+------------------------------------------------------+-----+
          |                                                      |
      locations: observe what is really on disk            adapters: transport, kinds,
      (nothing trusted from memory or exit codes)          sources, notifier
```

Three loops:

- **Sweep** (regular). Observe every location, record what is there, compare with policy and claims, and propose.
  A location it cannot reach is marked stale. It never concludes that something is gone or safe from silence.
- **Prepare** (on demand). A scheduler asks for these assets at that location. Gardener creates a claim, places what is
  missing, verifies it, and answers with paths, or with "not yet" and why.
- **Reclaim** (under pressure). A location above its high watermark produces one batch: "seven proposals free up to
  420 GiB, risk low". Approve it whole or item by item.

A small set of **actions** does all the work: `fetch`, `place`, `verify`, `adopt`, `protect`, `retire`. Larger things
are compositions: *move* is place, verify, retire; *archive* writes a self-describing bundle (manifest, provenance,
results, optionally a summary), verifies it, and only then proposes retiring the working data.

You meet it through a **web dashboard** (the state of the lab in one look, and where proposals are answered), a **CLI**,
and an **MCP server** so that AI agents can work with it: prepare assets, ask history, object. An AI agent can never
confirm a removal; only a person does.

## Principles that decide the shape

- **Removal is the last step of a verified chain,** never the first, and it waits for a person unless a policy says
  otherwise. A copy is first *earmarked*, and the bytes go when the window ends, if the evidence still holds.
- **Identity is content.** A folder name is a hint. Names lie: a folder listed as a finished model turned out to be a
  live engine's working files.
- **Observation over declaration.** Whatever can be read from a location is read. Projects are *proposed* from what is
  seen, and a person confirms.
- **An adapter's report of success is not evidence.** A copy is true because it was read back and matched.
- **Approvals bind to evidence.** If the next sweep sees anything different, the approval is void and the proposal is
  made again.
- **Structured records are lossless forever; only unstructured exhaust may be lossy.** Provenance and manifests are
  never summarised.
- **No numbers in code and no secrets in state.** Periods, thresholds and budgets are the site's policy. Gardener uses
  the access its host already has.

## What it is not

- **Not a scheduler.** Which machine runs a job, when, on which GPU, stays with Nomad, Kubernetes or whatever you use.
  Gardener controls the *data* on machines, never the compute. Nothing in its core imports or names a scheduler.
- **Not a backup system.** It keeps one promise: an original has the copies its policy requires.
- **Not a monitoring system.** It notifies about its own proposals and exposes metrics and events for yours.
- **Not an interpreter of results.** It can say where results are, what produced them and when. What they mean is for
  whoever reads them.
- **Not tied to any site.** A real network is one configuration, kept in that site's own repository. This repository
  names no machine, address, path or account.

## Prior art

The design was checked against what already exists, so as not to rebuild it.

- **Nomad** schedules compute and knows nothing about content, so it matches only at the edges. It stays the scheduler,
  and Gardener meets it at three seams: jobs become claims, `where(asset)` advises its placement, and its event stream
  is an input.
- **[Rucio](https://rucio.cern.ch)** (CERN) matches most of the concepts. It was studied in a bounded proof of concept
  ([`pocs/baby-rucio-poc-1.md`](pocs/baby-rucio-poc-1.md)) and not adopted: it delegates transfers to FTS or Globus, has
  no confirmation or preview before deleting, and costs more to run than one person's lab should carry. Several of its
  ideas are borrowed: removal in two stages, an owner with a budget, time-limited claims, least-recently-used as a signal,
  and quarantine before deleting what nothing knows.
- **Kubernetes caches** (KServe's local model cache, Fluid) cover placement only, and need Kubernetes.

## Reading order

1. [`docs/design/baseline.md`](docs/design/baseline.md): the product vision (the problems, who takes part, and the service
   blueprint of ten journeys), then the concepts, the loops, the boundaries, and what is and is not this repository's
   concern.
2. [`docs/design/architecture.md`](docs/design/architecture.md): the technical solution architecture: technologies, components
   and runtime views (Mermaid), key algorithms, non-functional requirements, and the technical policy story designs follow.
3. [`pocs/baby-rucio-poc-1.md`](pocs/baby-rucio-poc-1.md): the proof of concept on Rucio.

## Contributing

Not yet: there is nothing to build on. When there is, the rules are in [`CLAUDE.md`](CLAUDE.md): Rust, one workspace,
tests first, a defect gets a reproducing test before a fix, work on `main`, and nothing site-specific in this repository.

## Licence

[Apache 2.0](LICENSE).
