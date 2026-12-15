---
schema_version: 1
id: TC-1301
title: As a user, I should see the liquid_fill_guage graphs shows on the Looker Explorer
product: Advanced Analytics
feature: Events Visualization Plugin
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C1985314
  jira: []
---

## Objective

As a user, I should see the liquid_fill_guage graphs shows on the Looker Explorer

## Preconditions

- Generate the Event From Event Generator
- Navigate to the shared folder
- Click the Page Events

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

Migrated from TestRail C1985314. Source section: Looker functionality > Events > Visualization Plugin.
