---
schema_version: 1
id: TC-1262
title: Simulate to remove the visualization plug and see if user is able to generate the dashboard either
  explorer
product: Advanced Analytics
feature: Negative Testing Negative Functional Test
component: looker-negative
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
  - C1981526
  jira: []
---

## Objective

Simulate to remove the visualization plug and see if user is able to generate the dashboard either explorer

## Preconditions

- Apply the GCP access

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Remove the visualization plugin from the VM | Looker ML should do the error handling and return the error message |
| 2 | Remove the configuration from the Looker config | — |
| 3 | Check the Dashboard | — |

## Expected Results

- Looker ML should do the error handling and return the error message

## Notes

Migrated from TestRail C1981526. Source section: Looker functionality > Negative Testing > Negative Functional Test.
