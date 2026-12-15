---
schema_version: 1
id: TC-1453
title: As a user I should see drill down view with Timestamp, Policy Name, Enforce Policy Name, Policy
  Version, Policy Action, Enforce Policy Action under Alert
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
  - C2154240
  jira: []
---

## Objective

As a user I should see drill down view with Timestamp, Policy Name, Enforce Policy Name, Policy Version, Policy Action, Enforce Policy Action under Alert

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
| 4 | 4.Check the Device related dimensions | — |
| 5 | 5.Select the Alert measure | — |
| 6 | 6.Click the Alert measure | — |
| 7 | 7.Check the drill down dimension for | — |
| 8 | a. Timestamp | — |
| 9 | b. Policy Name | — |
| 10 | c. Enforce Policy Name | — |
| 11 | d. Policy Version (When the Policy Version ready on the Looker ML, add this test case back) - https://netskope.atlassian.net/browse/ENG-538822 | — |
| 12 | e. Policy Action | — |
| 13 | f. Enforce Policy Action | — |
| 14 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C2154240. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP Looker dimension > Measure > Drill-down Views.
