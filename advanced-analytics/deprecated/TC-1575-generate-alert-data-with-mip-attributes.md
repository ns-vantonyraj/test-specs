---
schema_version: 1
id: TC-1575
title: Generate Alert data with MIP attributes
product: Advanced Analytics
feature: Deprecated
component: unassigned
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
  - C2397733
  jira: []
---

## Objective

Generate Alert data with MIP attributes

## Preconditions

- NA

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Post mock alert data with MIP attributes | 1. No error in the ETL jobs |
| 2 | — | 2. Data seen in BQ table |

## Expected Results

- 1. No error in the ETL jobs
- 2. Data seen in BQ table

## Notes

Migrated from TestRail C2397733. Source section: Deprecated.
