---
schema_version: 1
id: TC-2986
title: Validate Filters Data Discrepancy  on the explorer of % of Applications Missing Key Privacy Features
  widget
product: Advanced Analytics
feature: NAA P2 Dashboard GDPR Dashboard
component: looker-dashboards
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
  - C2464035
  jira: []
---

## Objective

Validate Filters Data Discrepancy  on the explorer of % of Applications Missing Key Privacy Features widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Measures - Sharing Personal Info With 3rd Parties- Yes, Access Other Apps-Yes, Who Owns the Data-Vendor, Control Data-yes, Page Events Application, Application Sharing PII data With 3rd Parties, Application With Vendor data ownership, Application Accessing other Applications On mobile, Applications Accessing Privacy data On mobile |
| 3 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Sharing Personal Info With 3rd Parties- Yes, Access Other Apps-Yes, Who Owns the Data-Vendor, Control Data-yes, Page Events Application, Application Sharing PII data With 3rd Parties, Application With Vendor data ownership, Application Accessing other Applications On mobile, Applications Accessing Privacy data On mobile

## Notes

Migrated from TestRail C2464035. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > GDPR Dashboard.
