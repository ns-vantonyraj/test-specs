---
schema_version: 1
id: TC-1614
title: Pause/Fail the pipeline while receiving MIP data
product: Advanced Analytics
feature: Microsoft Information Protection MIP Data
component: mip-enrichment
owner: '@ns-mhirwani'
priority: P0
category:
- functional
test_layer: api
automation_status: not-automatable
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
automation:
  test_refs: []
traceability:
  covers:
  - C2397772
  jira: []
---

## Objective

Pause/Fail the pipeline while receiving MIP data

## Preconditions

- NA

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | All the data should be processed after unpause/unfail |

## Expected Results

- All the data should be processed after unpause/unfail

## Notes

Migrated from TestRail C2397772. Source section: Microsoft Information Protection > MIP Data.
