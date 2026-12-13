# Gardener: instructions for Claude

Gardener makes sure the right assets (models, datasets, container images, lake assets) are in the right place for jobs,
and nowhere else for longer than needed. Read `docs/design/baseline.md` (the concepts, and in section 11 what is and is
not this repository's concern) and `docs/design/architecture.md` (how it is built) before doing anything.

- **This repository is public and works in concepts.** No machine name, address, user path, account, email address or
  token, anywhere: code, tests, documents, examples, commit messages. A real network is one configuration, kept in that
  site's own private repository. Examples here use an invented network.
- **Rust**, one workspace. `gardener-core` knows no scheduler, no transport and no site; each outside system is an
  adapter behind a trait.
- **Use the eleven words of `baseline.md` section 2** (asset, kind, class, location, copy, claim, relation, policy,
  event, project, database) and no synonyms, in code and in prose. Terms that are not concepts are defined once in the
  baseline's glossary; do not coin others, and do not use a new word for something that has one ("state", never
  "catalogue"; "event", never "ledger" or "log entry").
- **Work is tracked in Ceetrix.** Frame work as stories; requirements and design before tasks; a finished task names
  its commit. A story is a vertical increment of value whose design builds just enough of each layer for it, and layer
  work lands in the first story that needs it (`baseline.md` section 1.4, "From the blueprint to stories"). Never cut a
  story by layer.
- Tests first. A defect gets a reproducing test before a fix. No magic numbers: periods, thresholds and counts are
  policy in a site's configuration.
- No branches; work on `main`. Commit with the GitHub no-reply address configured in this checkout.
- Removing bytes is the last step of a verified chain and waits for a person unless a policy says otherwise.

## Coherence

Ceetrix does not yet check that a story's requirements and design agree with the baseline, the architecture and the
stories already created. Until it does, every story passes this gate **before** its PRD or design is saved, and the
result is posted as a comment on the story.

1. **Vocabulary.** Only the eleven words and the derived words (action, approval level, disposition). No synonym
   (search for node, blob, agent (an "AI agent" is an actor, section 1.3), catalogue, ledger, tombstone and the like).
2. **Problem trace.** It serves at least one of P1 to P6 in `baseline.md` section 1.2, and is justified by a journey step
   (`Jn.m`, baseline section 1.4) it implements **or** a rollout ring (baseline section 8) it enables. It names its
   ring, and its acceptance list includes a ring-0 fault scenario it survives (a verification that lies, a wrong class, a
   torn copy, whichever applies). If it serves no problem, or neither implements a step nor enables a ring, stop and ask
   the owner.
3. **Boundary.** Core names no scheduler, site or transport. Nothing allocates compute. No site name, address, path or
   account appears anywhere.
4. **Interfaces.** Every trait, type, event or table it introduces or changes is looked up in
   `docs/design/traceability.md`. Each interface has one owner story. A change must stay compatible, or be recorded as
   an amendment with the affected stories listed.
5. **Safety rules.** Which of the baseline's design rules (section 4) and the architecture's rules (section 4) it relies
   on, and which test layer (architecture section 12) covers each.
6. **Dependencies.** It needs only earlier stories and creates no cycle. It builds no layer element that it does not
   itself use.
7. **Scope.** The PRD's acceptance criteria cover everything the design names. No silent reduction.
8. **Numbers.** Every number is policy with an owner, or is listed in `architecture.md` section 14.

Rules:

- **Amend the documents first, then the story,** with the owner's approval. Never the reverse. If a story contradicts the
  baseline or the architecture, the story is wrong until the owner says otherwise.
- **After any design change,** re-run the gate for every story that shares an interface with it, using the matrix.
- **Independent review** (if the owner has approved it): a fresh agent receives the baseline, the architecture, the
  matrix and the draft, not the author's conclusion, and reports the failures of the gate.
- Update `docs/design/traceability.md` in the same commit as the story's documents.
