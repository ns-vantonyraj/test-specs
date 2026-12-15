---
schema_version: 1
id: TC-1000
title: Page events, User related dimensions
product: Advanced Analytics
feature: The Major Data Collections Page Events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_epdlp_tests.py
    name: TestEPDLPEndToEnd::test_epdlp_user
traceability:
  covers:
  - C1502464
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.016
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Page events, User related dimensions

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and not query error |
| 2 | Open the Explorer | — |
| 3 | Go to Page Event | — |
| 4 | Check the User related dimensions | — |
| 5 | a. Browser | — |
| 6 | b. Browser Version | — |
| 7 | c. Device Type | — |
| 8 | d. Hostname | — |
| 9 | e. Organization Unit | — |
| 10 | f. Organization Unit Level 1 | — |
| 11 | g. Organization Unit Level 2 | — |
| 12 | h. Organization Unit Level 3 | — |
| 13 | i. Organization Unit Level 4 | — |
| 14 | j. OS | — |
| 15 | k. OS Version | — |
| 16 | l. User | — |
| 17 | m. User Agent | — |
| 18 | n. User Group | — |
| 19 | o. User IP | — |

## Expected Results

- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C1502464. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
