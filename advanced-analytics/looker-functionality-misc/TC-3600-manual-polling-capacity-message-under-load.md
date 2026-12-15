---
schema_version: 1
id: TC-3600
title: 'Manual: polling capacity message under load'
product: Advanced Analytics
feature: Looker functionality MISC
component: looker-misc
owner: '@ns-mhirwani'
priority: P1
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
  - C50965687
  jira: []
---

## Objective

Manual: polling capacity message under load

## Preconditions

- Load conditions that trigger the long-polling guard can be reproduced on the instance.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Drive load until the long-polling guard engages. | The UI shows the friendly "Query polling capacity reached" message rather than an endless spinner. Manual — forced load conditions. |
| 2 | Observe the UI. | — |

## Expected Results

- The UI shows the friendly "Query polling capacity reached" message rather than an endless spinner. Manual — forced load conditions.

## Notes

Migrated from TestRail C50965687. Source section: Looker functionality > MISC.
