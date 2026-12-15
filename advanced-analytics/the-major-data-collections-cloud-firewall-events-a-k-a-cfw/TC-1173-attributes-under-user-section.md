---
schema_version: 1
id: TC-1173
title: Attributes under User Section
product: Advanced Analytics
feature: The Major Data Collections Cloud Firewall events a.k.a CFW events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_cfw_tests.py
    name: TestRavenEndToEnd::test_cfw_user
traceability:
  covers:
  - C1502650
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.014
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Attributes under User Section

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
| 3 | Go to Cloud Firewall Events | — |
| 4 | Check User Related Dimension | — |
| 5 | a. Device Type | — |
| 6 | b. Organization Unit | — |
| 7 | c. Organization Unit Level1 | — |
| 8 | d. Organization Unit Level2 | — |
| 9 | e. Organization Unit Level3 | — |
| 10 | f. Organization Unit Level4 | — |
| 11 | g. OS | — |
| 12 | h. OS Version | — |
| 13 | i. User | — |
| 14 | j. User Group | — |
| 15 | k. User IP | — |
| 16 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502650. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Cloud Firewall events a.k.a CFW events.
