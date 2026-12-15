---
schema_version: 1
id: TC-1023
title: Alerts - Dimensions under General Section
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
    name: TestRavenEndToEnd::test_alert16
traceability:
  covers:
  - C1502491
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

Alerts - Dimensions under General Section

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
| 4 | Check the General related dimensions | — |
| 5 | a. Access Method | — |
| 6 | b. Activity | — |
| 7 | c. Application Activity | — |
| 8 | d. Bypass Traffic (Yes/No) | — |
| 9 | e. Bytes Downloaded | — |
| 10 | f. Bytes Uploaded | — |
| 11 | g. Connection Domain | — |
| 12 | h. Connection End Time | — |
| 13 | i. Connection ID | — |
| 14 | j. Connection Start Time | — |
| 15 | k. Creation Timestamp | — |
| 16 | l. Forward To Proxy Profile | — |
| 17 | m. Gateway | — |
| 18 | n. HTTP Transaction Count | — |
| 19 | o. JA3 | — |
| 20 | p. JA3s | — |
| 21 | q. Netskope Host POP | — |
| 22 | r. Netskope Host POP Location | — |
| 23 | s. SSL Decrypt Policy (Yes/No) | — |
| 24 | t. Total Bytes | — |
| 25 | u. Traffic Type | — |
| 26 | v. Transaction ID | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502491. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
