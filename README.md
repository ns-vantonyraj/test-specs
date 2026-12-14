# test-specs

The single source of truth for every test: automated, manual backlog, and
not-automatable. One Markdown file per test case.

**This repo contains no code and no logic.** If a change needs behaviour, it
belongs in [`rail2git`](../rail2git). That rule exists so QA owners can review
this repo without reading Python.

## Layout

```
<product>/<feature>/TC-xxxx-<slug>.md   specs — human and PR owned
_meta/products.yaml                     product -> owner, TC id range, TestRail suites
_meta/testrail-map.yaml                 TestRail custom fields -> frontmatter
_migration/testrail/<date>/cases.json   frozen TestRail snapshot
_migration/mapping.json                 TestRail id -> TC id -> test refs
_migration/review-queue.md              decisions below the confidence threshold
_status/<TC>.json                       per-run state, written by CI
```

## Adding a test case

1. Allocate an id from your product's range:
   `rail2git ids --meta _meta/products.yaml --product advanced-analytics`
2. Create `<product>/<feature>/TC-xxxx-<slug>.md`.
3. Fill the frontmatter and all five body sections. An empty section fails CI —
   a spec nobody can run from is worse than no spec.
4. Open a PR. Your CODEOWNERS entry reviews it.

## The one field you should not hand-edit

`runtime:` is machine-owned and rewritten nightly. Per-run history lives in
`_status/`. Editing either by hand is silently undone.

## How CI validates this repo

Every PR touching `*.md` or `_meta/` runs `rail2git validate`, which checks:

- the frontmatter against the JSON Schema
- that all five body sections exist and are non-empty
- that TC ids are globally unique

It does **not** check that `automation.test_refs` point at real tests — those
live in other repositories, so that check runs there, against a checkout of
this repo.

## Status

M1 scaffold. One worked example in `examples/`. The suite 929 import has not
run yet.
