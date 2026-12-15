---
schema_version: 1
id: TC-1223
title: As a user, I should see the Cloud Firewall Events shows on the Looker Explorer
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
  - C1981487
  jira: []
---

## Objective

As a user, I should see the Cloud Firewall Events shows on the Looker Explorer

## Preconditions

- 0. Generate the Event From Event Generator
- 1. Navigate to the shared folder
- 2. Click the Cloud Firewall Events

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Select a dimensions | the Cloud Firewall Events shows on the Looker Explorer |
| 2 | Select a MEASURES | — |
| 3 | Run | — |

## Expected Results

- the Cloud Firewall Events shows on the Looker Explorer

## Notes

Migrated from TestRail C1981487. Source section: Looker functionality > Events > Data Collections.
