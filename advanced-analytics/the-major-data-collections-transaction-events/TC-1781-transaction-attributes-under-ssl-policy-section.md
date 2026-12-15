---
schema_version: 1
id: TC-1781
title: Transaction - Attributes under SSL Policy section
product: Advanced Analytics
feature: The Major Data Collections Transaction events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2460591
  jira: []
---

## Objective

Transaction - Attributes under SSL Policy section

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure each of the dimensions has data and not query error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Transaction Events | — |
| 4 | 4.Check the SSL Policy related dimensions | — |
| 5 | a. Bypass Reason | — |
| 6 | b. Bypass Traffic (Yes / No) | — |
| 7 | c. Server SSL Error | — |
| 8 | Click Run | — |

## Expected Results

- Make sure each of the dimensions has data and not query error

## Notes

Migrated from TestRail C2460591. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
