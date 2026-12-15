---
schema_version: 1
id: TC-1607
title: Multiple attribute values in the same event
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
  superseded_by: TC-1587
automation:
  test_refs: []
traceability:
  covers:
  - C2397765
  jira: []
---

## Objective

Multiple attribute values in the same event

## Preconditions

- NA

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Check that attributes  map as expected with the attributes in in prev category | Attributes should map as expected with the attributes in in prev category |

## Expected Results

- Attributes should map as expected with the attributes in in prev category

## Notes

Migrated from TestRail C2397765. Source section: Deprecated.
