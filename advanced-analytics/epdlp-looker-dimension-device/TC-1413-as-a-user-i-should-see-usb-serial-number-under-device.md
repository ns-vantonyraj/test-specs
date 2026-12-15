---
schema_version: 1
id: TC-1413
title: As a user I should see USB Serial Number  under device dimension
product: Advanced Analytics
feature: EPDLP Looker dimension device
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
    name: TestEPDLPEndToEnd::test_epdlp_device
traceability:
  covers:
  - C2104686
  jira: []
---

## Objective

As a user I should see USB Serial Number  under device dimension

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | As a user I should see USB Serial Number  under device dimension |

## Expected Results

- As a user I should see USB Serial Number  under device dimension

## Notes

Migrated from TestRail C2104686. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP Looker dimension > device.
