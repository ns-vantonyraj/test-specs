---
schema_version: 1
id: TC-3148
title: Verify Dashboard Title Display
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
  - C2464198
  jira: []
---

## Objective

Verify Dashboard Title Display

## Preconditions

- Data should be populated in the Dashboard

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Advanced Analytics Training Resources dashboard. | The title "Advanced Analytics Training Resources" is prominently displayed at the top left. |

## Expected Results

- The title "Advanced Analytics Training Resources" is prominently displayed at the top left.

## Notes

Migrated from TestRail C2464198. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Advanced Analytics Training Resources.
