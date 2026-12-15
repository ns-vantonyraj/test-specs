---
schema_version: 1
id: TC-1242
title: As a user, I should see Network Streering works properly on the Looker explorer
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
  - C1981506
  jira: []
---

## Objective

As a user, I should see Network Streering works properly on the Looker explorer

## Preconditions

- 0. Generate the Event From Event Generator
- 1. Navigate to the shared folder
- 2. Click the Network Streering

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

Migrated from TestRail C1981506. Source section: Looker functionality > Dashboard (Netskope Lib) > DEM Dashboard.
