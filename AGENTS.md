# skills-market: agent guide

This repository is data: the skills a Mighty console offers under **Import from market**. It holds no
application code. `README.md` is the rulebook. Read it before changing anything.

- **Author from mighty-platform, not here.** A session there runs `/author-skill`: it writes
  `skills/<key>/SKILL.md`, rebuilds the index, runs the checks and opens a pull request on this repository.
- **A skill is edited in place.** Its checksum in `index.json` is its version. A company that imported it is
  offered the change as an update.
- **Never write `index.json` by hand.** `node scripts/build-index.mjs` writes it. Commit the skill and the
  index together.
- **Before a pull request:** `node scripts/build-index.mjs --check`, then from a mighty-platform checkout
  `pnpm --filter @mighty/web skills:check <this checkout>`, the console's own rules.
- **`main` takes pull requests only, with the `check` job green.** Never push to `main`. The owner merges.
- No secret belongs in this repository. A deployment reads it with its own read-only token once the
  repository is private.
