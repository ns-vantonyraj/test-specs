---
schema_version: 1
id: TC-1452
title: As a user I should see drill down view with Policy Name, Enforce Policy Name, Policy Version, Policy
  Action, Enforce Policy Action under Policy
product: Advanced Analytics
feature: Measure Drill-down Views
component: looker-events
owner: '@ns-mhirwani'
priority: P2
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
  - C2154238
  jira: []
---

## Objective

As a user I should see drill down view with Policy Name, Enforce Policy Name, Policy Version, Policy Action, Enforce Policy Action under Policy

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure the each of the dimension has the data and not query error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Endpoint Event | — |
| 4 | 4.Check the Policy related dimensions | — |
| 5 | 5.Select the Policy Measure | — |
| 6 | 6.Click the Policy Measure | — |
| 7 | 7.Check the drill down dimension for | — |
| 8 | a.  Policy Name | — |
| 9 | b. Enforce Policy Name | — |
| 10 | c. Policy Version | — |
| 11 | d. Policy Action | — |
| 12 | e. Enforce Policy | — |
| 13 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C2154238. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP Looker dimension > Measure > Drill-down Views.
