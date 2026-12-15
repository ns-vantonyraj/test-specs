---
schema_version: 1
id: TC-3413
title: Filter on Source IP CIDR Range IP Filters for Incident Events
product: Advanced Analytics
feature: Looker Features IP Range Filter
component: looker-events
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
  - C2551506
  jira: []
---

## Objective

Filter on Source IP CIDR Range IP Filters for Incident Events

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Incident Events. | Looker should not return query error and related IP range should be displayed |
| 2 | Select any  Source IP dimension | — |
| 3 | Select any IP Filters:  Source IP CIDR Range and input the range as "163.116.177.0/24" | — |
| 4 | run the query. | — |

## Expected Results

- Looker should not return query error and related IP range should be displayed

## Notes

Migrated from TestRail C2551506. Source section: Looker functionality > Events > Looker Features > IP Range Filter.
