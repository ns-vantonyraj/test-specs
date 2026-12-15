---
schema_version: 1
id: TC-3453
title: Alerts - Malsite Severity
product: Advanced Analytics
feature: The Major Data Collections Alerts
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_alerts_tests.py
    name: TestRavenEndToEnd::test_alert_malsite_severity
traceability:
  covers:
  - C2571089
  jira: []
---

## Objective

Alerts - Malsite Severity

## Preconditions

- https://netskope.atlassian.net/browse/ENG-834444
- PR: https://github.com/netSkope/data-eng-aws/pull/683/files

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2571089. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
