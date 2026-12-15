---
schema_version: 1
id: TC-3167
title: Verify Responsiveness on Different Screen Sizes
product: Advanced Analytics
feature: NAA P2 Dashboard Advanced Analytics Training Resources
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
  - C2464217
  jira: []
---

## Objective

Verify Responsiveness on Different Screen Sizes

## Preconditions

- Data should be populated in the Dashboard

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Resize the browser window to various common screen sizes (e.g., desktop, tablet, mobile). | The dashboard layout adjusts gracefully, and all elements remain visible and usable without excessive scrolling or overlapping. |

## Expected Results

- The dashboard layout adjusts gracefully, and all elements remain visible and usable without excessive scrolling or overlapping.

## Notes

Migrated from TestRail C2464217. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Advanced Analytics Training Resources.
