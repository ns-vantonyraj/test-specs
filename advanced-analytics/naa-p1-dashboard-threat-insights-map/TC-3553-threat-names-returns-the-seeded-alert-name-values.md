---
schema_version: 1
id: TC-3553
title: Threat Names returns the seeded alert_name values in relative order
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Insights Map
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C49313910
  jira: []
---

## Objective

Threat Names returns the seeded alert_name values in relative order

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send ranking events with alert_type='Malware' (in the Names filter list) and distinct alert_name | 1. Widget returns the seeded alert_name values in the expected relative order |
| 2 | Run the Threat Names widget query scoped to the scenario user_prefix | 2. Exact count integers are not asserted (event-loss tolerant) |
| 3 | Assert exact alert_name value-string presence + relative order (exact counts dropped) | — |

## Expected Results

- 1. Widget returns the seeded alert_name values in the expected relative order
- 2. Exact count integers are not asserted (event-loss tolerant)

## Notes

Migrated from TestRail C49313910. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Insights Map.
