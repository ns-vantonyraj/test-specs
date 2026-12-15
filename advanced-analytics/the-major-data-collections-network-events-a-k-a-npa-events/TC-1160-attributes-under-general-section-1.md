---
schema_version: 1
id: TC-1160
title: Attributes under General Section - 1
product: Advanced Analytics
feature: The Major Data Collections Network events a.k.a NPA events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_npa_tests.py
    name: TestRavenEndToEnd::test_npa_general
traceability:
  covers:
  - C1502636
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
| 3 | Go to Network Event | — |
| 4 | Check the General related dimensions | — |
| 5 | a. Access Method | — |
| 6 | b. Bytes Downloaded | — |
| 7 | c. Bytes Uploaded | — |
| 8 | d. Client Packets | — |
| 9 | e. End Time | — |
| 10 | f. IP Protocol | — |
| 11 | g. Netskope Host POP | — |
| 12 | h. Netskope Host POP Location | — |
| 13 | i. Private App Tag | — |
| 14 | j. Protocol | — |
| 15 | k. Publisher CN | — |
| 16 | l. Publisher Name | — |
| 17 | m. Server Packets | — |
| 18 | n. Session DurationSession ID | — |
| 19 | o. Start Time | — |
| 20 | p. Total Bytes | — |
| 21 | q. Total Packets | — |
| 22 | r. Traffic Type | — |
| 23 | s. Tunnel Type | — |
| 24 | t. Tunnel Up Time | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502636. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events.
