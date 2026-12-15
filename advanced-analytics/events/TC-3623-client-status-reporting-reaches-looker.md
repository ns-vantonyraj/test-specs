---
schema_version: 1
id: TC-3623
title: Client status reporting reaches Looker
product: Advanced Analytics
feature: Events
component: looker-events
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
  - C51096792
  jira: []
---

## Objective

Client status reporting reaches Looker

## Preconditions

- The client-status event ingestion is active; the Devices events query returns data on the environment.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Wait for the client-status event to land in Looker (bounded wait). | The reported client status row is present in Looker (NPLAN-3900 / ENG-560212). |
| 2 | Query the client status reporting view for the reported client. | — |

## Expected Results

- The reported client status row is present in Looker (NPLAN-3900 / ENG-560212).

## Notes

Migrated from TestRail C51096792. Source section: Looker functionality > Events.
