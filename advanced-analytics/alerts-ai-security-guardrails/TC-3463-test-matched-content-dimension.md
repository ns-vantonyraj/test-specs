---
schema_version: 1
id: TC-3463
title: Test matched_content dimension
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
    name: TestAISecurityAlertsEndToEnd::test_matched_content_dimension
traceability:
  covers:
  - C48354348
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.017
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Test matched_content dimension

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

Migrated from TestRail C48354348. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts > AI Security Guardrails.
