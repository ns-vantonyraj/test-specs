---
schema_version: 1
id: TC-3617
title: NAA UI anchor normalizer — tile title normalization battery
product: Advanced Analytics
feature: NAA UI
component: naa-ui
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/naa_ui/test_naa_ui_anchor_normalizer.py
    name: test_anchor_normalizer_battery
traceability:
  covers:
  - C51096786
  jira: []
---

## Objective

NAA UI anchor normalizer — tile title normalization battery

## Preconditions

- None (pure function test, no browser).

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Feed known tile-title variants (numbers, units, percentages, versions, IPv4, bytes) to the anchor normalizer. | Every variant normalizes to its pinned form — the comparison logic that the tile baselines depend on is correct. |
| 2 | Compare the normalized output against the pinned expectations. | — |

## Expected Results

- Every variant normalizes to its pinned form — the comparison logic that the tile baselines depend on is correct.

## Notes

Migrated from TestRail C51096786. Source section: NAA UI.
