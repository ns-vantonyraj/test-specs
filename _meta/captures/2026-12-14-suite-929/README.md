# Capture — TestRail project 17 / suite 929 (Advanced Analytics)

Taken **2026-12-14T22:30:48Z** from `https://netskope.testrail.net`.

This directory is the evidence behind every spec in `advanced-analytics/`. It
exists so the store can be audited without access to TestRail: what the source
said, what the reconciler concluded, and how to reproduce both.

## Contents

| file | what it is |
|---|---|
| `snapshot-929.json` | Normalised capture — 2,900 cases (verbatim API objects, unchanged) and 181 section records, sorted by id. This is the input `rail2git import` consumed. |
| `mapping.json` | Per-case reconcile decision: bucket, bound tests, suggestions. |
| `reconcile-report.md` | The same findings as prose, section by section. |
| `duplicate-titles.md` | Cases sharing a title within one section — overlap candidates for triage. |

`snapshot-929.json` sha256:

```
38f5cd76c38eb05123f51d172fc8f7f4a74bc31a08702ad4039633475fa8d3c9
```

## What it says

2,900 cases. TestRail's own flags:

- 686 `custom_automated = 1`
- 2,173 automatable but never automated
- 41 explicitly `custom_automatable = 0`

Reconciled against the code index (5,491 tests in `data_qe`):

| bucket | count |
|---|---:|
| matched — bound to code and flagged automated | 668 |
| flag_updates — a test binds it, TestRail says not automated | 13 |
| coverage_gap — automatable, nothing binds it | 2,164 |
| coverage_manual — not automatable, nothing binds it | 41 |
| reverse_orphans — flagged automated, nothing binds it | 14 |
| duplicates — one case bound by more than one test | 12 |
| orphan_ids — code binds a case in another suite | 2,866 |

## How it was produced

The pull ran through `tr.py` (TestRail API v2, 100 rows per page, resumable
through 429 backoff). Then:

```bash
rail2git capture --cases cases-929.json --sections sections-929.json \
    --project 17 --suite 929 --out snapshot-929.json

rail2git import --snapshot snapshot-929.json --specs <spec root> \
    --meta _meta/products.yaml --product advanced-analytics --apply

rail2git reconcile --snapshot snapshot-929.json \
    --repo ../data-qe --out reconcile/
```

Reproduce by re-running the pull and the three commands above. Re-importing is
idempotent: cases already claimed in `traceability.covers` are skipped, so a
re-run creates nothing.
