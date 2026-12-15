---
schema_version: 1
id: TC-3444
title: As a user, I should see the page_metrics_aggregate ingested data from Page event
product: Advanced Analytics
feature: Industry Benchmark View and Tables Aggregation Table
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
  - C2569090
  jira: []
---

## Objective

As a user, I should see the page_metrics_aggregate ingested data from Page event

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Schema: | — |
| 2 | field name | — |
| 3 | type | — |
| 4 | note | — |
| 5 | ns_tenant_id | — |
| 6 | INTEGER | — |
| 7 | aggregate on | — |
| 8 | event_timestamp_date | — |
| 9 | TIMESTAMP | — |
| 10 | aggregate on | — |
| 11 | traffic_type | — |
| 12 | STRING | — |
| 13 | aggregate on | — |
| 14 | sum_distinct_sites | — |
| 15 | INTEGER | — |
| 16 | SUM(count) | — |
| 17 | data_processing_ts | — |
| 18 | TIMESTAMP | — |
| 19 | added after data aggregated | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2569090. Source section: Looker functionality > Dashboard (Netskope Lib) > Industry Benchmarks > Industry Benchmark View and Tables > Aggregation Table.
