---
schema_version: 1
id: TC-1588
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
  - path: data_qe/tests/raven_tests/raven_app_tests.py
    name: TestRavenEndToEnd::test_app_mip
traceability:
  covers:
  - C2397746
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
| 2 | Filter the attribute | No errors when filter is added |

## Expected Results

- Attribute value should match the value in the event
- No errors when filter is added

## Notes

Migrated from TestRail C2397746. Source section: Microsoft Information Protection > MIP Data.
