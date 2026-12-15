---
schema_version: 1
id: TC-1451
title: As a user I should see drill down view with Timestamp,  Device Name, User, Hostname under Event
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
  - C2154237
  jira: []
---

## Objective

As a user I should see drill down view with Timestamp,  Device Name, User, Hostname under Event

## Preconditions

- Ingest the Event

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | — |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Endpoint Event | — |
| 4 | 4.Check the Device related dimensions | — |
| 5 | 5.Check the Event Measure | — |
| 6 | 6.Select the Event Measure | — |
| 7 | 7.Check the drill down dimension for | — |
| 8 | a. Policy Name | — |
| 9 | b. Enforce Policy Name | — |
| 10 | c. Policy Version | — |
| 11 | d. Policy Action | — |
| 12 | e. Enforce Policy | — |
| 13 | Click Run | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2154237. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP Looker dimension > Measure > Drill-down Views.
