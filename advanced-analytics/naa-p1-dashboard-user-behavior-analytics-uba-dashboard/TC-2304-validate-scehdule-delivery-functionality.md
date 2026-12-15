---
schema_version: 1
id: TC-2304
title: Validate Scehdule Delivery functionality
product: Advanced Analytics
feature: NAA P1 Dashboard User Behavior Analytics (UBA) Dashboard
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
  - C2462728
  jira: []
---

## Objective

Validate Scehdule Delivery functionality

## Preconditions

- 1. Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | On the dashboard click the hamburger button | The dashboard should be sent to the mailbox |
| 2 | Click the scheduler delivery | — |
| 3 | Click the Test now. | — |

## Expected Results

- The dashboard should be sent to the mailbox

## Notes

Migrated from TestRail C2462728. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Behavior Analytics (UBA) Dashboard.
