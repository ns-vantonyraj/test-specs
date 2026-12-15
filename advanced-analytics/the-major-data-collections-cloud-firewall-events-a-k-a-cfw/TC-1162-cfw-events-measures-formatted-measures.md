---
schema_version: 1
id: TC-1162
title: CFW Events - Measures - Formatted Measures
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
    name: TestRavenEndToEnd::test_cfw_format_measures
traceability:
  covers:
  - C1502638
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

CFW Events - Measures - Formatted Measures

## Preconditions

- 1.Ingest the test event via the data-qe
- 2.Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension and measures should have the data. |
| 3 | Go to Cloud Firewall Event | — |
| 4 | Check the Formatted measures | — |
| 5 | a. Sum - Bytes Downloaded (GB) | — |
| 6 | b. Sum - Bytes Downloaded (KB) | — |
| 7 | c. Sum - Bytes Downloaded (MB) | — |
| 8 | d. Sum - Bytes Uploaded (GB) | — |
| 9 | e. Sum - Bytes Uploaded (KB) | — |
| 10 | f.  Sum - Bytes Uploaded (MB) | — |
| 11 | g. Sum - Packets Received (GB) | — |
| 12 | h. Sum - Packets Received (KB) | — |
| 13 | i.  Sum - Packets Received (MB) | — |
| 14 | j.  Sum - Packets Sent (GB) | — |
| 15 | k.  Sum - Packets Sent (KB) | — |
| 16 | l.   Sum - Packets Sent (MB) | — |
| 17 | m.  Sum - Total Bytes (GB) | — |
| 18 | n.  Sum - Total Bytes (KB) | — |
| 19 | o.  Sum - Total Bytes (MB) | — |
| 20 | p.  Sum - Total Packets (GB) | — |
| 21 | q.  Sum - Total Packets (KB) | — |
| 22 | r.  Sum - Total Packets (MB) | — |
| 23 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C1502638. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Cloud Firewall events a.k.a CFW events.
