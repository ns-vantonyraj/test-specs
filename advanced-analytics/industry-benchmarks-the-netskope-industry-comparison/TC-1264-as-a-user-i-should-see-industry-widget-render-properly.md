---
schema_version: 1
id: TC-1264
title: As a user, I should see Industry Widget render properly under Industry Benchmark
product: Advanced Analytics
feature: Industry Benchmarks The Netskope Industry Comparison Dashboard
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
  - C1981584
  jira: []
---

## Objective

As a user, I should see Industry Widget render properly under Industry Benchmark

## Preconditions

- 0. Generate the Event From Event Generator
- 1. Navigate to the shared folder
- 2. Click the Industry Benchmarks

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Check the visulization view | the user should see the visualization graph |
| 2 | Scroll to top | — |

## Expected Results

- the user should see the visualization graph

## Notes

Migrated from TestRail C1981584. Source section: Looker functionality > Dashboard (Netskope Lib) > Industry Benchmarks > The Netskope Industry Comparison Dashboard.
