# Gardener: instructions for Claude

Gardener makes sure the right assets (models, datasets, container images, lake assets) are in the right place for jobs,
and nowhere else for longer than needed. Read `docs/design/baseline.md` (the concepts, and in section 11 what is and is
not this repository's concern) and `docs/design/architecture.md` (how it is built) before doing anything.

- **This repository is public and works in concepts.** No machine name, address, user path, account, email address or
  token, anywhere: code, tests, documents, examples, commit messages. A real network is one configuration, kept in that
  site's own private repository. Examples here use an invented network.
- **Rust**, one workspace. `gardener-core` knows no scheduler, no transport and no site; each outside system is an
  adapter behind a trait.
- **Use the ten words of `baseline.md` section 2** (asset, kind, class, location, copy, claim, relation, policy, event,
  project)
  and no synonyms, in code and in prose.
- **Work is tracked in Ceetrix.** Frame work as stories; requirements and design before tasks; a finished task names
  its commit.
- Tests first. A defect gets a reproducing test before a fix. No magic numbers: periods, thresholds and counts are
  policy in a site's configuration.
- No branches; work on `main`. Commit with the GitHub no-reply address configured in this checkout.
- Removing bytes is the last step of a verified chain and waits for a person unless a policy says otherwise.
