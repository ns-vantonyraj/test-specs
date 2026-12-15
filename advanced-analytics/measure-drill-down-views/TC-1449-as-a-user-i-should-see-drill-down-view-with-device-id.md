---
schema_version: 1
id: TC-1449
title: As a user I should see drill down view with Device ID, Device Name, Device Serial Number, Hardware
  Device Type, Model, Manufacturer User, Hostname under device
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
  - C2154181
  jira: []
---

## Objective

As a user I should see drill down view with Device ID, Device Name, Device Serial Number, Hardware Device Type, Model, Manufacturer User, Hostname under device

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | As a user I should see drill down view with Device ID, Device Name, Device Serial Number, Hardware Device Type, Model, Manufacturer User, Hostname under device |
| 2 | 2.Open the Explorer | Make sure the each of the dimension has the data and not query error |
| 3 | 3.Go to Endpoint Event | — |
| 4 | 4.Check the device related dimensions | — |
| 5 | 5.Select the Device Measure | — |
| 6 | 6.Click the device measure | — |
| 7 | 7.Check the drill down dimension for | — |
| 8 | a. Device ID | — |
| 9 | b. Device Name | — |
| 10 | c. Device Serial Number | — |
| 11 | d. Hardware Device Type | — |
| 12 | e. Model | — |
| 13 | f. Manufacturer User | — |
| 14 | g. Hostname | — |
| 15 | Click Run | — |

## Expected Results

- As a user I should see drill down view with Device ID, Device Name, Device Serial Number, Hardware Device Type, Model, Manufacturer User, Hostname under device
- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C2154181. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP Looker dimension > Measure > Drill-down Views.
