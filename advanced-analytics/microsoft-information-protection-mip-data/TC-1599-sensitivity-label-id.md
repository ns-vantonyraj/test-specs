---
schema_version: 1
id: TC-1599
title: Sensitivity Label ID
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
  test_refs: []
traceability:
  covers:
  - C2397757
  jira: []
---

## Objective

Sensitivity Label ID

## Preconditions

- NA

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Check attribute value | 1. Attribute value should match the value in the event |
| 2 | Filter the attribute | 2. No errors when filter is added |

## Expected Results

- 1. Attribute value should match the value in the event
- 2. No errors when filter is added

## Notes

Migrated from TestRail C2397757. Source section: Microsoft Information Protection > MIP Data.
