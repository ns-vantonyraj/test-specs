---
schema_version: 1
id: TC-1056
title: Filter on Destination IP CIDR Range IP Filters for Alert Events
product: Advanced Analytics
feature: Looker Features IP Range Filter
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: not-automatable
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
automation:
  test_refs: []
traceability:
  covers:
  - C1502529
  jira: []
---

## Objective

Filter on Destination IP CIDR Range IP Filters for Alert Events

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Alert Events. | Looker should not return query error and related IP range should be displayed |
| 2 | Select any Destination IP dimension | — |
| 3 | Select any IP Filters: Destination IP CIDR Range and input the range as "163.116.177.0/24" | — |
| 4 | run the query. | — |

## Expected Results

- Looker should not return query error and related IP range should be displayed

## Notes

Migrated from TestRail C1502529. Source section: Looker functionality > Events > Looker Features > IP Range Filter.
