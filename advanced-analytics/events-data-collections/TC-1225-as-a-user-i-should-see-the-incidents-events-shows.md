---
schema_version: 1
id: TC-1225
title: As a user, I should see the Incidents Events shows on the Looker Explorer
product: Advanced Analytics
feature: Events Data Collections
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_looker_dimension_sweep_tests.py
    name: TestLookerDimensionSweep::test_dimension_sweep
traceability:
  covers:
  - C1981489
  jira: []
---

## Objective

As a user, I should see the Incidents Events shows on the Looker Explorer

## Preconditions

- 0. Generate the Event From Event Generator
- 1. Navigate to the shared folder
- 2. Click the Incidents Events

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Select a dimensions | the Incidents Events shows on the Looker Explorer |
| 2 | Select a MEASURES | — |
| 3 | Run | — |

## Expected Results

- the Incidents Events shows on the Looker Explorer

## Notes

Migrated from TestRail C1981489. Source section: Looker functionality > Events > Data Collections.
