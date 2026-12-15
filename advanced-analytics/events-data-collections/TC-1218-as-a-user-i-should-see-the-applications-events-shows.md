---
schema_version: 1
id: TC-1218
title: As a user, I should see the Applications Events shows on the Looker Explorer
product: Advanced Analytics
feature: Events Data Collections
component: looker-events
owner: '@ns-mhirwani'
priority: P2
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
  - C1951531
  jira: []
---

## Objective

As a user, I should see the Applications Events shows on the Looker Explorer

## Preconditions

- App is installed on mobile device and in logged-out state

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to messaging app on mobile device | Messaging app login page is displayed |

## Expected Results

- Messaging app login page is displayed

## Notes

Migrated from TestRail C1951531. Source section: Looker functionality > Events > Data Collections.
