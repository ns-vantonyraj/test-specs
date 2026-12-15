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
  test_refs: []
traceability:
  covers:
  - C2397736
  jira: []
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
| 1 | Check attribute value | 1. Attribute value should match the value in the event |
| 2 | Add the attribute in a filter | 2. No errors when filter is added |

## Expected Results

- 1. Attribute value should match the value in the event
- 2. No errors when filter is added

## Notes

Migrated from TestRail C2397736. Source section: Microsoft Information Protection > MIP Data.
