# Mighty skills market

The curated skills a Mighty console offers on its Skills page, under **Import from market**. The console reads
`index.json` from this repository's `main` branch, at the address its `AI_SKILL_MARKET_URL` names:

```
https://raw.githubusercontent.com/mighty-hq/skills-market/main/index.json
```

This repository is to be private; until it is, anything committed here is public. The console fetches the index
and each skill with one read-only token, `AI_MARKET_GITHUB_TOKEN`, which it sends only to this repository's own
addresses. It stays public until every console that sets `AI_SKILL_MARKET_URL` carries the token support and sets
the token: made private earlier, it answers 404 to a console without the token, and that console reads the market
as unavailable.

## Layout

- `index.json`: `{ "version": 1, "skills": [{ "key", "name", "description", "url", "bytes", "sha256" }] }`, at
  most 500 entries. It is generated: never edit it by hand.
- `skills/<key>/SKILL.md`: one file per skill. A frontmatter with `name` and `description`, then the instructions
  the assistant follows, in Markdown.
- `scripts/build-index.mjs`: checks every skill and writes `index.json`.

## What the console holds a skill to

- **key**: 2 to 40 lower-case letters and digits joined by single hyphens, a letter first. Not the key of a skill
  the product already ships: each product reserves its own. A company that already holds the key sees the entry
  as "Key in use".
- **name** at most 80 characters, **description** at most 240, the instructions at most 12,000 characters, the
  file at most 65,536 bytes of UTF-8. The file's own `name` and `description` win over the index's.
- **bytes** and **sha256** are the file's exact size and SHA-256. A file that does not match its entry is refused
  as corrupt.
- An import is pinned to the entry a person was shown. A company that imported a skill keeps its copy, and its
  Skills page offers a changed entry as an update.

## Adding or changing a skill

1. Write or edit `skills/<key>/SKILL.md`, or remove `skills/<key>/` to retire the skill.
2. Run `node scripts/build-index.mjs` (Node 20 or later). It checks every skill and writes `index.json`.
3. From a checkout of a Mighty product, with its packages built, run
   `pnpm --filter @mighty/<app> skills:check <absolute path to this checkout>`. It applies the console's own rules,
   that app's reserved keys among them, and prints `examined=N refused=M`. These rules need a product, so they run
   on your machine, not in this repository's CI. It clears one app: a key another product reserves still passes
   it and is refused at that product's import. After removing the last skill, pass `--expect-empty`.
4. Commit the skill and `index.json` together on a branch and open a pull request into `main`: `main` takes only a
   pull request whose `check` job passes. The workflow in `.github/workflows` fails a change whose `index.json` is
   not what the skills make. A pull request's template asks for step 3's last line.

GitHub serves raw files from a cache for up to five minutes, so in the first minutes after a push the console may
read a changed skill as corrupt. It settles once the index and the file are served from the same commit.

## Authoring from a Claude session

A skill here is normally written by the `market-authoring` skill of a mighty-platform checkout, started there with
`/author-skill`; the steps above are the by-hand route. It never edits a clone of this repository: it adds a
worktree of the clone on a branch `author/<key>-<UTC stamp>`, writes the skill there, and runs `build-index.mjs`,
its `--check` and `skills:check`. After its author says go, it pushes that branch and opens a draft pull request
whose body carries each check's last line. It never merges and never pushes to `main`: a person marks the pull
request ready and merges it.
