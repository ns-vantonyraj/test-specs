---
schema_version: 1
id: TC-1177
title: Attributes under General Section - 1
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
    name: TestRavenEndToEnd::test_cfw_general
traceability:
  covers:
  - C1502655
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.023
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Attributes under General Section - 1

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
| 4 | Check General Related Dimension | — |
| 5 | a. Access Method | — |
| 6 | b. Bytes Downloaded | — |
| 7 | c. Bytes Uploaded | — |
| 8 | d. Client Packets | — |
| 9 | e. IP Protocol | — |
| 10 | f. Netskope Host POP | — |
| 11 | g. Netskope Host POP Location | — |
| 12 | h. Protocol | — |
| 13 | i. Server Packets | — |
| 14 | j. Session Duration | — |
| 15 | k. Session ID | — |
| 16 | l. Start Time | — |
| 17 | m. Total Bytes | — |
| 18 | n. Total Packets | — |
| 19 | o. Traffic Type | — |
| 20 | Click run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502655. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Cloud Firewall events a.k.a CFW events.
