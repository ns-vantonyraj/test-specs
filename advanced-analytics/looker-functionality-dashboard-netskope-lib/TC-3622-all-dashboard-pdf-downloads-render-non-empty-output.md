---
schema_version: 1
id: TC-3622
title: All dashboard PDF downloads render non-empty output
product: Advanced Analytics
feature: Looker functionality Dashboard (Netskope Lib)
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C51096791
  jira: []
---

## Objective

All dashboard PDF downloads render non-empty output

## Preconditions

- The shipped dashboards exist in the Netskope Library; the Looker renderer (tiled, 545x842) is available.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | For each shipped dashboard, resolve its dashboard id by title. | Every downloaded PDF is non-empty — no dashboard was removed, renamed, or failed to render (catches visualization-plugin / render regressions). |
| 2 | Trigger the PDF render task (tiled) and poll until complete. | — |
| 3 | Download the rendered PDF and check the byte size. | — |

## Expected Results

- Every downloaded PDF is non-empty — no dashboard was removed, renamed, or failed to render (catches visualization-plugin / render regressions).

## Notes

Migrated from TestRail C51096791. Source section: Looker functionality > Dashboard (Netskope Lib).
