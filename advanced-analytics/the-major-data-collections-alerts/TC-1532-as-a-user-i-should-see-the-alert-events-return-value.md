---
schema_version: 1
id: TC-1532
title: As a user, I should see the alert events return value for shared_credential_user
product: Advanced Analytics
feature: The Major Data Collections Alerts
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_alerts_tests.py
    name: TestRavenEndToEnd::test_alert_shared_credential_user
traceability:
  covers:
  - C2270256
  jira: []
---

## Objective

As a user, I should see the alert events return value for shared_credential_user

## Preconditions

- Ingest the test event via the data-qe

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension and measures should have the data. |
| 3 | Go to Alert Event | — |
| 4 | Check the User measures | — |
| 5 | a. Select Shared Credential user | — |
| 6 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C2270256. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
