---
schema_version: 1
id: TC-1240
title: As a user, I should see Bandwidth Comsumption works properly on the Looker Explorer
product: Advanced Analytics
feature: Dashboard (Netskope Lib) DEM Dashboard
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
  - C1981504
  jira: []
---

## Objective

As a user, I should see Bandwidth Comsumption works properly on the Looker Explorer

## Preconditions

- Generate the Event From Event Generator
- Navigate to the shared folder
- Click the Bandwidth Comsumption

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Check the visulization view | the user should see the visualization graph |

## Expected Results

- the user should see the visualization graph

## Notes

Migrated from TestRail C1981504. Source section: Looker functionality > Dashboard (Netskope Lib) > DEM Dashboard.
