---
schema_version: 1
id: TC-1288
title: As a user, I should see Trend of Application Risk Score Widget render properly under Industry Benchmark
product: Advanced Analytics
feature: Industry Benchmarks Application Risk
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
  - C1981608
  jira: []
---

## Objective

As a user, I should see Trend of Application Risk Score Widget render properly under Industry Benchmark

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
| 2 | Scroll to Application Risk | — |

## Expected Results

- the user should see the visualization graph

## Notes

Migrated from TestRail C1981608. Source section: Looker functionality > Dashboard (Netskope Lib) > Industry Benchmarks > Application Risk.
