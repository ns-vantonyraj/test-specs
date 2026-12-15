---
schema_version: 1
id: TC-3598
title: 'Manual: one-time-login share flow'
product: Advanced Analytics
feature: Looker functionality MISC
component: looker-misc
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: not-automatable
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
automation:
  test_refs: []
traceability:
  covers:
  - C50965685
  jira: []
---

## Objective

Manual: one-time-login share flow

## Preconditions

- A share link can be generated for a NAA dashboard or look.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Generate a one-time-login share link. | The share link grants one-time access to the content. Manual — email-link driven. |
| 2 | Open it in a fresh (logged-out) session. | — |
| 3 | Verify access to the shared content. | — |

## Expected Results

- The share link grants one-time access to the content. Manual — email-link driven.

## Notes

Migrated from TestRail C50965685. Source section: Looker functionality > MISC.
