---
schema_version: 1
id: TC-1024
title: Alerts - Dimensions under IaaS CSA Section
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
    name: TestRavenEndToEnd::test_alert9
traceability:
  covers:
  - C1502492
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.019
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Alerts - Dimensions under IaaS CSA Section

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
| 4 | Check the IaaS CSA related dimensions | — |
| 5 | a. CSA Account ID | — |
| 6 | b. CSA Account Name | — |
| 7 | c. CSA Asset Tags | — |
| 8 | d. CSA Profile Name | — |
| 9 | e. CSA Region Name | — |
| 10 | f. CSA Resource Category | — |
| 11 | g. CSA Rule Name | — |
| 12 | h. CSA Severity | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502492. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
