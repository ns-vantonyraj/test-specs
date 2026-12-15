---
schema_version: 1
id: TC-1230
title: As a user, I should see the Timeline Bar graphs shows on the Looker Explorer
product: Advanced Analytics
feature: Events Visualization Plugin
component: looker-events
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
  - C1981494
  jira: []
---

## Objective

As a user, I should see the Timeline Bar graphs shows on the Looker Explorer

## Preconditions

- 0. Generate the Event From Event Generator
- 1. Navigate to the shared folder
- 2. Click the Page Events

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Select a dimensions | the user should see the visualization graph |
| 2 | Visualization Graph | — |
| 3 | Run | — |

## Expected Results

- the user should see the visualization graph

## Notes

Migrated from TestRail C1981494. Source section: Looker functionality > Events > Visualization Plugin.
