---
schema_version: 1
id: TC-1450
title: As a user I should see drill down view with User, Hostname, Device Classification, OS User Name
  under User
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
  - C2154182
  jira: []
---

## Objective

As a user I should see drill down view with User, Hostname, Device Classification, OS User Name under User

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
| 4 | 4.Check the device related dimensions | — |
| 5 | 5.Select the User Measure | — |
| 6 | 6.Click the User Measure | — |
| 7 | 7.Check the drill down dimension for | — |
| 8 | a. User | — |
| 9 | b. Hostname | — |
| 10 | c. Device Classification | — |
| 11 | d. OS User Name | — |
| 12 | click run | — |

## Expected Results

- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C2154182. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP Looker dimension > Measure > Drill-down Views.
