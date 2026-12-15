---
schema_version: 1
id: TC-1244
title: As a user, I should see Tenant Overview works properly on the Looker explolrer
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
  - C1981508
  jira: []
---

## Objective

As a user, I should see Tenant Overview works properly on the Looker explolrer

## Preconditions

- 0. Generate the Event From Event Generator
- 1. Navigate to the shared folder
- 2. Click the Tenant Overview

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

Migrated from TestRail C1981508. Source section: Looker functionality > Dashboard (Netskope Lib) > DEM Dashboard.
