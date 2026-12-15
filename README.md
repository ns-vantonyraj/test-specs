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
_meta/captures/<date>-suite-<id>/       frozen TestRail snapshot, reconcile evidence
_meta/reports/                          dedup and other analysis — regenerable, never applied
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

Suite 929 (Advanced Analytics) is imported: **2,900 specs** across 158 feature
folders — 686 automated, 2,173 manual-backlog, 41 not-automatable. Reconciled
against the code index, 668 automation claims are backed by a bound test, 2,164
cases are automatable with nothing binding them, and 14 claims have no test
behind them at all.

Ownership is assigned: `_meta/owners.yaml` groups the 158 feature folders into
12 families and `rail2git ownership` applied it, so every spec names a real
owner. `_meta/products.yaml` assigns all 21 suites of project 17.

`component:` comes from the same worksheet, so every spec names both an owner
and a component. One thing remains open: the three products that have not been
imported yet still carry a placeholder owner, so the first person to import one
has to claim it, and their component names will need the same treatment.

`examples/example-spec.md` is documentation and is deliberately outside the
`TC-*.md` glob, so it is not validated by CI.
