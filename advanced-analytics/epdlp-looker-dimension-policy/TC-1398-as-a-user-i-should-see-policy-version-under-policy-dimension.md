---
schema_version: 1
id: TC-1398
title: As a user I should see Policy Version under policy dimension
product: Advanced Analytics
feature: EPDLP Looker dimension policy
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_epdlp_tests.py
    name: TestEPDLPEndToEnd::test_epdlp_policy
traceability:
  covers:
  - C2104669
  jira: []
---

## Objective

As a user I should see Policy Version under policy dimension

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | As a user I should see Policy Version under policy dimension |
| 2 | Open the Explorer | Make sure the each of the dimension has the data and not query error |
| 3 | Go to Endpoint Event | — |
| 4 | Check the Policy related dimensions | — |
| 5 | a. Policy Version | — |
| 6 | Click Run | — |

## Expected Results

- As a user I should see Policy Version under policy dimension
- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C2104669. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP Looker dimension > policy.
