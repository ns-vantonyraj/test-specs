---
schema_version: 1
id: TC-1021
title: Alerts - Dimensions under DLP Section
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
    name: TestRavenEndToEnd::test_alert7
traceability:
  covers:
  - C1502489
  jira: []
---

## Objective

Alerts - Dimensions under DLP Section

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
| 4 | Check the DLP related dimensions | — |
| 5 | a. DLP File name | — |
| 6 | b. DLP Incident ID | — |
| 7 | c. DLP Is Unique Count (Yes/No) | — |
| 8 | d. DLP Parent Incident ID | — |
| 9 | e. DLP Profile | — |
| 10 | f. DLP Rule | — |
| 11 | g. DLP Rule Count | — |
| 12 | h. DLP Rule Score | — |
| 13 | i. DLP Rule Severity | — |
| 14 | j. DLP Rule Unique Count | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502489. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
