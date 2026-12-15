---
schema_version: 1
id: TC-1578
title: Encryption Status
product: Advanced Analytics
feature: Microsoft Information Protection MIP Data
component: mip-enrichment
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_alerts_tests.py
    name: TestRavenEndToEnd::test_alert_mip
traceability:
  covers:
  - C2397736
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

Encryption Status

## Preconditions

- NA

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Check attribute value | Attribute value should match the value in the event |
| 2 | Add the attribute in a filter | No errors when filter is added |

## Expected Results

- Attribute value should match the value in the event
- No errors when filter is added

## Notes

Migrated from TestRail C2397736. Source section: Microsoft Information Protection > MIP Data.
