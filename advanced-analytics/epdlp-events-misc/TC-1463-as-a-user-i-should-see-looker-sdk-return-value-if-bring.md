---
schema_version: 1
id: TC-1463
title: As a user, I should see looker SDK return value if bring unexpected field
product: Advanced Analytics
feature: EPDLP Events MISC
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
    name: TestEPDLPEndToEnd::test_epdlp_negative
traceability:
  covers:
  - C2186210
  jira: []
---

## Objective

As a user, I should see looker SDK return value if bring unexpected field

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2186210. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > MISC.
