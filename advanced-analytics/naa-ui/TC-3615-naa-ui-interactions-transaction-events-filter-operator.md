---
schema_version: 1
id: TC-3615
title: NAA UI interactions — Transaction Events filter operator restriction (W2 witness)
product: Advanced Analytics
feature: NAA UI
component: unassigned
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C51096784
  jira: []
---

## Objective

NAA UI interactions — Transaction Events filter operator restriction (W2 witness)

## Preconditions

- The filter-operator restriction (ns-inject.js, webui change W2) is deployed; the pinned operator list matches Looker 26.0.58.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Open Transaction Events - Activity Summary. | The operator combobox offers exactly the pinned 10 operators. The contains/matches-class operators are absent — if they appear, the ns-inject.js restriction broke (W2 regression). |
| 2 | Open a filter chip's edit overlay. | — |

## Expected Results

- The operator combobox offers exactly the pinned 10 operators. The contains/matches-class operators are absent — if they appear, the ns-inject.js restriction broke (W2 regression).

## Notes

Migrated from TestRail C51096784. Source section: NAA UI.
