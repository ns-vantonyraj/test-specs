---
schema_version: 1
id: TC-2985
title: Validate Data Discrepancy % of Applications Missing Key Privacy Features widget
product: Advanced Analytics
feature: NAA P2 Dashboard GDPR Dashboard
component: looker-dashboards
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
  - C2464034
  jira: []
---

## Objective

Validate Data Discrepancy % of Applications Missing Key Privacy Features widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Measures - Sharing Personal Info With 3rd Parties- Yes, Access Other Apps-Yes, Who Owns the Data-Vendor, Control Data-yes, Page Events Application, Application Sharing PII data With 3rd Parties, Application With Vendor data ownership, Application Accessing other Applications On mobile, Applications Accessing Privacy data On mobile |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Sharing Personal Info With 3rd Parties- Yes, Access Other Apps-Yes, Who Owns the Data-Vendor, Control Data-yes, Page Events Application, Application Sharing PII data With 3rd Parties, Application With Vendor data ownership, Application Accessing other Applications On mobile, Applications Accessing Privacy data On mobile

## Notes

Migrated from TestRail C2464034. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > GDPR Dashboard.
