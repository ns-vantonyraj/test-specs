---
schema_version: 1
id: TC-1577
title: Generate Incident data with MIP attributes
product: Advanced Analytics
feature: Deprecated
component: deprecated
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: deprecated
deprecated:
  reason: 'TestRail Deprecated section'
  since: '2026-11-26'
automation:
  test_refs: []
traceability:
  covers:
  - C2397735
  jira: []
---

## Objective

Generate Incident data with MIP attributes

## Preconditions

- NA

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Post mock incident data with MIP attributes | 1. No error in the ETL jobs |
| 2 | — | 2. Data seen in BQ table |

## Expected Results

- 1. No error in the ETL jobs
- 2. Data seen in BQ table

## Notes

Migrated from TestRail C2397735. Source section: Deprecated.
