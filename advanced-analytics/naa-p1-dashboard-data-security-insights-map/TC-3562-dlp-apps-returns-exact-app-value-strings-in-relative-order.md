---
schema_version: 1
id: TC-3562
title: DLP Apps returns exact app value strings in relative order including the leading-space value
product: Advanced Analytics
feature: NAA P1 Dashboard Data Security Insights Map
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
  - C49313920
  jira: []
---

## Objective

DLP Apps returns exact app value strings in relative order including the leading-space value

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send DLP alerts with distinct app values including the leading-space value " NS-Sourcecode-AI" | 1. Widget returns the expected app values in the expected relative order |
| 2 | Run the DLP Apps widget query scoped to the scenario user_prefix | 2. The leading space in " NS-Sourcecode-AI" is preserved verbatim (affects GROUP BY bucketing) |
| 3 | Assert exact value-string presence + relative order | — |

## Expected Results

- 1. Widget returns the expected app values in the expected relative order
- 2. The leading space in " NS-Sourcecode-AI" is preserved verbatim (affects GROUP BY bucketing)

## Notes

Migrated from TestRail C49313920. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Security Insights Map.
