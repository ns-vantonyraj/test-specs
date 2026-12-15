---
schema_version: 1
id: TC-1029
title: Alerts - Dimensions under Object Section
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
    name: TestRavenEndToEnd::test_alert14
traceability:
  covers:
  - C1502497
  jira: []
---

## Objective

Alerts - Dimensions under Object Section

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open the Explorer | — |
| 3 | Go to Alert Event | — |
| 4 | Check the Object related dimensions | — |
| 5 | a. From Object | — |
| 6 | b. Object ID | — |
| 7 | c. Object Name | — |
| 8 | d. Object Type | — |
| 9 | f. To Object | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502497. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
