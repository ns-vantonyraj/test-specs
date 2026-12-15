---
schema_version: 1
id: TC-3474
title: Test alert type and action should capture the block event
product: Advanced Analytics
feature: Alerts AI Security Guardrails
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_aisec_alerts_tests.py
    name: TestAISecurityAlertsEndToEnd::test_aisec_alert_type_block_action
traceability:
  covers:
  - C48419679
  jira: []
---

## Objective

Test alert type and action should capture the block event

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

Migrated from TestRail C48419679. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts > AI Security Guardrails.
