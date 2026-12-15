---
schema_version: 1
id: TC-1649
title: Attributes under Application CCI Section
product: Advanced Analytics
feature: The Major Data Collections Cloud Firewall events a.k.a CFW events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2449473
  jira: []
---

## Objective

Attributes under Application CCI Section

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Cloud Firewall Events | — |
| 4 | 4.Check Application CCI Related Dimension | — |
| 5 | a. CCI Application Category | — |
| 6 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2449473. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Cloud Firewall events a.k.a CFW events.
