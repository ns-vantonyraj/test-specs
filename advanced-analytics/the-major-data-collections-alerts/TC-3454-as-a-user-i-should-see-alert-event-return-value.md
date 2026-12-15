---
schema_version: 1
id: TC-3454
title: As a user, I should see alert event return value for the policy name for uba event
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
    name: TestRavenEndToEnd::test_alert_uba_policy_name
traceability:
  covers:
  - C2594276
  jira: []
---

## Objective

As a user, I should see alert event return value for the policy name for uba event

## Preconditions

- the policy field orders:
- - plc > policy > policy_name fields

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send the event payload by below combination | — |
| 2 | check the looker output for the alert type: uba and the policy name | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2594276. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
