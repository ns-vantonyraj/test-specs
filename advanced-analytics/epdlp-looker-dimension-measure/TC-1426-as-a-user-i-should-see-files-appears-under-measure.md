---
schema_version: 1
id: TC-1426
title: 'As a user I should see #Files appears under measure'
product: Advanced Analytics
feature: EPDLP Looker dimension Measure
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_epdlp_tests.py
    name: TestEPDLPEndToEnd::test_epdlp_count_timestamp_measures
traceability:
  covers:
  - C2104700
  jira: []
---

## Objective

As a user I should see #Files appears under measure

## Preconditions

- set measure to P1
- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | As a user I should see #Files works under measure |
| 2 | Open the Explorer | — |
| 3 | Go to Endpoint Event | — |
| 4 | Check the Files  measures | — |
| 5 | a. Select  file type dimension | — |
| 6 | b. Select #Files | — |
| 7 | Click Run | — |

## Expected Results

- As a user I should see #Files works under measure

## Notes

Migrated from TestRail C2104700. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP Looker dimension > Measure.
