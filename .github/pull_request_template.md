## The skill

<!-- One skill per pull request: its key, and whether it is new, changed or retired. -->

## The checks

- [ ] `node scripts/build-index.mjs --check` passes, and `index.json` is committed with the skill.
- [ ] `pnpm --filter @mighty/<app> skills:check <absolute path to this checkout>`, run from a checkout of a Mighty
      product, ends in the line below. A retire that removes the last skill passes `--expect-empty`.

App it was checked against:

Last line (`examined=N refused=M`):

```
examined= refused=
```

What that check does not cover, which the reviewer weighs:

- It clears one app only. A key another product reserves still passes it, and that product refuses the skill at
  import.
- It reads the files, not the product: it does not check that the tools the instructions name exist.
