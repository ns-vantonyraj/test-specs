---
schema_version: 1
id: TC-1606
title: Previous Sensitivity Label Vendor
product: Advanced Analytics
feature: Deprecated
component: deprecated
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: deprecated
deprecated:
  reason: 'TestRail Deprecated section'
  since: '2026-11-26'
automation:
  test_refs: []
traceability:
  covers:
  - C2397764
  jira: []
---

## Objective

Previous Sensitivity Label Vendor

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

Migrated from TestRail C2397764. Source section: Deprecated.
