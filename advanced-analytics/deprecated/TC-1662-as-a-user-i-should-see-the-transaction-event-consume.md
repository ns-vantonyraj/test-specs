---
schema_version: 1
id: TC-1662
title: As a user, I should see the transaction event consume to common / tenant project
product: Advanced Analytics
feature: Deprecated
component: unassigned
owner: '@ns-mhirwani'
priority: P3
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
  - C2449488
  jira: []
---

## Objective

As a user, I should see the transaction event consume to common / tenant project

## Preconditions

- Ingest the event to event forwarder

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | See the event consume to NAA and able to return the View from Trino | The User should see the data from the Transaction Events |

## Expected Results

- The User should see the data from the Transaction Events

## Notes

Migrated from TestRail C2449488. Source section: Deprecated.
