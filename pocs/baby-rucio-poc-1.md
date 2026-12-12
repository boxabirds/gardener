# POC 1: can Rucio do Gardener's job?

Status: **closed, 11 Dec 2026. Part A (documentation) done. Part B (run it) was not run: the owner accepted the
provisional reading in section 7 ("build small on its concepts") and moved on. Part B can be reopened if a plugin path
for transfers appears.**

This is a proof of concept, not a product feature. By the owner's rule, product engineering and specifications do not
apply: no Ceetrix story, no requirements document, no design before tasks, no tests-first. What a POC owes is an honest
answer to a question, with the evidence and what was not checked. Like the rest of this repository it names no real
machine, address or path.

(The file name uses the owner's nickname for the idea, "Baby Rucio": a small-site Gardener built on Rucio's concepts.
That is the thing this POC tests, not a name for any product.)

## 1. Why this POC exists

The owner does not want Gardener to build what already exists. Two comparisons were made first, from the concepts of
`docs/design/baseline.md` section 2:

- **Nomad** has no conceptual match for seven of the nine concepts. It matches partly on location (nodes and host
  volumes) and claim (an allocation holding a volume). It stays the scheduler; Gardener integrates with it at three
  seams (job list to claims, `where(asset)` advice, its event stream). Settled; not part of this POC.
- **Rucio** (CERN-origin scientific data management, Apache 2.0) matches strongly on most of the concepts. That makes
  it the one candidate that could make Gardener's own core unnecessary. Hence this POC.

Kubernetes-based tools (KServe's local model cache, Fluid) were looked at in passing. They cover `place` only, need
Kubernetes, and are prior art, not candidates, given `baseline.md` section 7.

## 2. The question

**Can Rucio, with at most small adapters we write, do Gardener's job on a site of one person, a handful of machines and
a mixed fleet? Or is it too heavy or the wrong shape, in which case why exactly?**

The answer is one of:

| Verdict | Meaning | What follows |
|---|---|---|
| **Adopt** | Rucio is the core; Gardener is configuration and adapters for it | `architecture.md` shrinks to the adapters, the probe, the testing strategy and the migration method |
| **Build small on its concepts** | The concepts transfer, the system does not | Gardener goes ahead, with a prior-art section naming what was borrowed and why not the rest |
| **Build Gardener** | Rucio does not fit | Gardener goes ahead as in `architecture.md`, with the reasons recorded |

## 3. What is already known (from published documentation and papers; not run)

Concept match, first pass. "Unverified" means a search summary said so or did not say, and no source page was read.

| Gardener | Rucio | Match |
|---|---|---|
| Asset | Data identifier (DID): file, dataset, container (a collection of datasets; not an OCI image) | Strong for models and datasets, weak for images |
| Kind | None; generic files and metadata | No |
| Class | Not a concept; approximated by a rule with no lifetime on a durable storage element | Partial |
| Location | Rucio Storage Element (RSE), several protocols each; a volatile RSE is outside rules and quotas | Strong |
| Copy | Replica, with states (available, bad, quarantined) | Strong |
| Claim | Replication rule with an optional lifetime; creates locks that block deletion; owned by an account, not a job | Strong, no scheduler tie |
| Policy | Rule: N copies on RSEs matching an expression; per-account quota | Strong for copy counts; idle-based retirement unclear |
| Relation | DID hierarchy gives `part-of`; `derived-from` and `requires` not seen | Partial |
| Approval levels | `ask_approval`, approve and deny, approvers per RSE, auto-approval under a size limit (2018 slides) | Partial: gates creating a rule, no gate on deletion found |
| Sweep (untracked, stale) | Dumper and auditor; dark data is quarantined and reaped | Strong, but dump-driven (declared catalogue) |
| `place`, `protect`, `verify` | Judge-evaluator, conveyor transfers, necromancer repairs bad replicas | Strong, needs a transfer service |
| `retire` | Tombstone, reaper deletes unlocked replicas | Strong |
| `fetch` from a publisher, `adopt` | Not seen; data enters by upload or registration | No (unverified) |
| `prepare` for a scheduler | Not a scheduler; a download client exists (unverified) | Partial |
| Events | Not confirmed | Unverified |

Cost, as published: a REST server, a database, about six daemons (each normally its own container, coordinating through
the database), an authentication method, and, when third-party transfer is needed, FTS as a further service. The
recommended deployment is Kubernetes with Helm; Docker and pip installs exist. The development environment has no
transfer capability in its basic form.

Maintenance: active. Release 42 dated 30 Nov 2026, a client release on 7 Dec 2026, LTS patch releases continuing.

## 4. Part A: six questions, answered from documentation

Each answer is tagged **read** (a Rucio documentation or source page was read), **summary** (a search summary only) or
**not found**. Part B exists to turn the decisive ones into **run**.

Dated 11 Dec 2026. Two pages were read in full by a fetch agent (transfers overview, deletion overview and reaper
manual); everything else is from search summaries of the official documentation, slides and third-party pages, and must
not be quoted as read.

| # | Question | Finding | Evidence |
|---|---|---|---|
| 1 | Can transfers run between plain-folder locations over ssh or the tailnet without FTS? | **Probably not as shipped.** The overview says "Currently, Rucio supports fts3 and globus", and that Rucio "doesn't execute the actual physical data movement" itself. It does not say how to move data with neither. A 2024 slide deck says a BitTorrent tool is "intended for small-scale evaluations"; no configuration page for it was found. The minimal transfer set is submitter, poller and finisher, with the preparer strongly recommended. RSE protocols found: POSIX (local filesystem), and gfal for WebDAV, xrootd and S3. An ssh or rsync protocol was **not found**. | **read** (overview); **summary** (BitTorrent, protocols) |
| 2 | Can existing files be registered by content identity without re-upload? How are they verified? | **Registration: yes.** The replica API adds replicas with scope, name, size, an optional **adler32** and **md5**, and a path for a non-deterministic RSE. Third-party tools (LIGO/Virgo, Rubin, an ORNL integration) register files already sitting at an RSE. **Identity: a gap.** The checksums are adler32 and md5, not SHA-256, which is what the first site's manifests hold. I found no SHA-256 field; it would be metadata. **Verification:** the auditor compares storage dumps with the catalogue and quarantines what it cannot match; the replica recoverer and necromancer re-copy a replica declared bad from another. I found no sampled-content recognition of untracked copies. | **summary**; the stock CLI's register-only flag was **not found** |
| 3 | Can a job's prestart step ask for assets, block, and set a lifetime? How fast against `cp`? | **Mechanism exists, shape differs.** A rule with a lifetime asks for a replica at an RSE; the client's download then fetches from the closest replica (geoip-based sorting). A site's guide describes the manual order: add a rule with a lifetime, wait for it to reach OK, then download. That is two steps and a wait on a conveyor pipeline, not one blocking call with a reason. Nothing found on speed. | **summary**; speed is for Part B |
| 4 | Can models, images, `derived-from`, `requires`, and a publisher or registry source be represented? | **Metadata, yes; relations and sources, no.** Generic key-value metadata exists on any DID, default in a JSON column, with plugins; it is not for relations. `part-of` is the dataset hierarchy. I found nothing for `derived-from` or `requires`, and nothing that fetches from a publisher or registry. A container image would be a file or a dataset of files, with its digest as metadata. | **summary** |
| 5 | Can idle removal be proposed to a person, not just executed? | **No, from the pages read.** Deletion is two-stage: a rule's expiry (or an explicit action) sets a tombstone, then the reaper deletes tombstoned replicas that no rule locks. A standard tombstone is derived from `accessed_at` ("supports LRU-based cleanup"); under space pressure (`MinFreeSpace`) the reaper deletes LRU, and with `greedyDeletion` it deletes everything eligible at once. The reaper's options include no dry run and no confirmation; a locked rule is the only veto. **Approval exists only on rule creation** (`ask_approval`). A dry-run option exists for a different daemon (atropos). How `accessed_at` is updated is not stated. | **read** (deletion overview, reaper manual); **summary** (approval, atropos) |
| 6 | What is the minimum deployment, and what does it cost one person to keep running? | **Heavy for one person, by its own documentation.** Server, database, and daemons that coordinate through the database. For transfers: preparer, submitter, poller, finisher, plus FTS (itself a service with a database) or Globus. SQLite is "for testing only". The recommended deployment is Kubernetes with Helm; Docker and pip exist. Authentication needs a method (userpass can be bootstrapped; OIDC for daemons in larger sites). A messaging daemon (hermes) sends events to ActiveMQ. No small-site guide was found. | **summary**; the dev environment's real footprint is for Part B |

What the findings do not settle:

- Whether a custom transfertool or a custom RSE protocol (an ssh one) can be written as a plugin. The docs say
  protocols can be added as plugins; no transfertool plugin interface was found.
- Whether Rucio can run with only the server, the database and the judge and reaper daemons, with Gardener-like code
  doing the byte movement and registering replicas afterwards. That would use Rucio as catalogue, rule engine and
  deleter only.
- Whether anything other than a replica registration can carry observed state (last read, open by a process) into
  the reaper's decision.

## 5. Part B: run it (not started)

Needs a scratch machine with Docker, chosen by the owner, and nothing on it that matters. The plan, if approved:

1. Start Rucio's development environment as documented.
2. Create three RSEs as plain folders and one as a stand-in for a store.
3. Register a few synthetic "assets" (invented files, sizes small enough to be quick, one deliberately a copy with a
   different content under the same name).
4. Walk the baseline's scenario: an asset arrives in the store; a rule places it on a second RSE with a lifetime;
   the lifetime ends; the replica is tombstoned and reaped; an unregistered file appears and the auditor finds it; one
   replica is corrupted and recovered.
5. Time `prepare`-like steps (rule with lifetime, then the client's download) against `cp` between the same folders.
6. Count what had to run, and how long it took one person to get it running.

Nothing in the lab is touched. The result is a verdict in section 2's table.

## 6. Out of scope

Nomad integration, any Gardener code, and any change to a real site. If the verdict is "Build Gardener", the next
document is a revision of `docs/design/architecture.md`, not this one.

## 7. Verdict

**Accepted by the owner on 11 Dec 2026 without Part B: "build small on its concepts". What follows is the reading
after Part A. What was borrowed is in `docs/design/architecture.md` section 3.2.**

Rucio matches the concepts better than anything else examined, and its catalogue, rules and deletion pipeline are the
parts worth borrowing. It does **not** do what makes Gardener's first site need Gardener, as far as the documentation
shows:

- It does not move bytes: it delegates to FTS or Globus, neither small, and no ssh path was found.
- It has no confirm step or preview before deletion, and approval gates rule creation only.
- It has no pull from a publisher or registry, no `derived-from` or `requires`, and its checksums are not SHA-256.
- It costs more to run than a single person's lab should carry, by its own recommendation (Kubernetes, SQLite for tests).

The likely outcome is **"Build small on its concepts"**: Gardener goes ahead, and `docs/design/architecture.md` gains a
prior-art section saying what was borrowed (replica, rule with lifetime and locks, tombstone then reap, an auditor over
dumps, approval before commitment) and why the system was not adopted. The one thing that could overturn this is
Part B showing that a custom transfer path and a small daemon set (section 4, last bullet) make Rucio a catalogue and
deletion engine we only feed. That is worth a bounded run, not a rebuild.

Not checked, and so not claimed: Rucio's source; the Globus and BitTorrent transfertools; any release newer than the
documentation read; whether the name "Rucio" is a registered mark.
