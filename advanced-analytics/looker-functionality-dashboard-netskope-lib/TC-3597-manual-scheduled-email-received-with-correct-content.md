---
schema_version: 1
id: TC-3597
title: 'Manual: scheduled email received with correct content'
product: Advanced Analytics
feature: Looker functionality Dashboard (Netskope Lib)
component: looker-dashboards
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
  - C50965684
  jira: []
---

## Objective

Manual: scheduled email received with correct content

## Preconditions

- A mailbox reachable by the Looker scheduler; a dashboard schedulable for email delivery.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Schedule a dashboard email for the near term. | The email arrives at the scheduled time with correct content; scheduler error emails or destination-permission failures are failures. Manual — needs a mailbox; the UI flow (schedule lifecycle) proves create/list/delete only. |
| 2 | Wait for the scheduled time. | — |
| 3 | Inspect the received email. | — |

## Expected Results

- The email arrives at the scheduled time with correct content; scheduler error emails or destination-permission failures are failures. Manual — needs a mailbox; the UI flow (schedule lifecycle) proves create/list/delete only.

## Notes

Migrated from TestRail C50965684. Source section: Looker functionality > Dashboard (Netskope Lib).
