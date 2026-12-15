---
schema_version: 1
id: TC-3203
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard User Investigation Dashboard - correct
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
  - C2464423
  jira: []
---

## Objective

Validate the filters on the dashboard

## Preconditions

- 1. Filtes should be populated with values

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Validate the following filters on top of the dashboard with default values: | 1. Filter should be present with default value |
| 2 | Event Date - is in the last 7 days | 2. User should be able to change the filter |
| 3 | Activity - is any value | 3. Filter values on AWS looker should match the GCP looker |
| 4 | Application - is any value | — |
| 5 | Access Method - is Client or Explicit Proxy or IPSec or Local Proxy or Mobile Profile or Reverse Proxy | — |
| 6 | User - is any value | — |
| 7 | Apply specific filter | — |
| 8 | Event Date - is in the last 7 days | — |
| 9 | Activity - is Create | — |
| 10 | Application - is 00497f07-b7da-4b5f-bc28-f5dec33d2625 | — |
| 11 | Access Method - is Client or Explicit Proxy or IPSec or Local Proxy or Mobile Profile or Reverse Proxy | — |
| 12 | User - is 0o2tgklqcdvzwkp6fm8nuiht | — |
| 13 | Validate all the values inside the filters | — |

## Expected Results

- 1. Filter should be present with default value
- 2. User should be able to change the filter
- 3. Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2464423. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Investigation Dashboard - correct.
