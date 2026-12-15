---
schema_version: 1
id: TC-3476
title: As a User, I should see the Alert File Name and Alert File Paths Populate when use destination_file_name
  / destination_file_path
product: Advanced Analytics
feature: The Major Data Collections Alerts
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_alerts_tests.py
    name: TestRavenEndToEnd::test_content_alert_primary_field_precedence
traceability:
  covers:
  - C48611337
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.02
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

As a User, I should see the Alert File Name and Alert File Paths Populate when use destination_file_name / destination_file_path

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

Migrated from TestRail C48611337. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
