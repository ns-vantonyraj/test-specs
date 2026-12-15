---
schema_version: 1
id: TC-1239
title: As a user, I should see all the Widget render properly under Industry Benchmark
product: Advanced Analytics
feature: Industry Benchmarks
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
  - C1981503
  jira: []
---

## Objective

As a user, I should see all the Widget render properly under Industry Benchmark

## Preconditions

- Generate the Event From Event Generator
- Navigate to the shared folder
- Click the Industry Benchmarks

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Check the visulization view | the user should see the visualization graph |
| 2 | The data display from | — |
| 3 | daily_malsite_aggregate | — |
| 4 | daily_malware_aggregate | — |
| 5 | daily_event_metrics_aggregate | — |
| 6 | tenant_metadata | — |
| 7 | appinfo | — |

## Expected Results

- the user should see the visualization graph

## Notes

Migrated from TestRail C1981503. Source section: Looker functionality > Dashboard (Netskope Lib) > Industry Benchmarks.
