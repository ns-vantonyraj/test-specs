---
schema_version: 1
id: TC-1773
title: Device - Measures Maximum Historical Client Status Last Update Time
product: Advanced Analytics
feature: The Major Data Collections Device Events a.k.a Client Status Events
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
  - C2460583
  jira: []
---

## Objective

Device - Measures Maximum Historical Client Status Last Update Time

## Preconditions

- Ingest the test event via the data-qe
- Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Device/Client Status Event | — |
| 4 | 4.Check the #Maximum Historical Client Status Last Update Time measures | — |
| 5 | a. Select #Maximum Historical Client Status Last Update Time measures | — |
| 6 | b. Select  Client Status Last Update Time dimension | — |
| 7 | Click on Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2460583. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Device Events a.k.a Client Status Events.
