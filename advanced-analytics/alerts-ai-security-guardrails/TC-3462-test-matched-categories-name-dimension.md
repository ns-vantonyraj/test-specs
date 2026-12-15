---
schema_version: 1
id: TC-3462
title: Test matched_categories_name dimension
product: Advanced Analytics
feature: Alerts AI Security Guardrails
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_aisec_alerts_tests.py
    name: TestAISecurityAlertsEndToEnd::test_matched_categories_name_dimension
traceability:
  covers:
  - C48354347
  jira: []
---

## Objective

Test matched_categories_name dimension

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

Migrated from TestRail C48354347. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts > AI Security Guardrails.
