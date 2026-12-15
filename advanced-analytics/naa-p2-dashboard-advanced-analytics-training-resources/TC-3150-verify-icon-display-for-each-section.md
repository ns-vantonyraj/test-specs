---
schema_version: 1
id: TC-3150
title: Verify Icon Display for Each Section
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
  - C2464200
  jira: []
---

## Objective

Verify Icon Display for Each Section

## Preconditions

- Data should be populated in the Dashboard

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Advanced Analytics Training Resources dashboard. | Each section (1-6) displays a relevant icon above its "Open in New Tab" link. |

## Expected Results

- Each section (1-6) displays a relevant icon above its "Open in New Tab" link.

## Notes

Migrated from TestRail C2464200. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Advanced Analytics Training Resources.
