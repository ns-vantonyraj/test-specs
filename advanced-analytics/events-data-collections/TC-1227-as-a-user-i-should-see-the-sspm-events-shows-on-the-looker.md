---
schema_version: 1
id: TC-1227
title: As a user, I should see the SSPM Events shows on the Looker Explorer
product: Advanced Analytics
feature: Events Data Collections
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C1981491
  jira: []
---

## Objective

As a user, I should see the SSPM Events shows on the Looker Explorer

## Preconditions

- Generate the Event From Event Generator
- Navigate to the shared folder
- Click the SSPM Events

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Select a dimensions | the SSPM Events shows on the Looker Explorer |
| 2 | Select a MEASURES | — |
| 3 | Run | — |

## Expected Results

- the SSPM Events shows on the Looker Explorer

## Notes

Migrated from TestRail C1981491. Source section: Looker functionality > Events > Data Collections.
