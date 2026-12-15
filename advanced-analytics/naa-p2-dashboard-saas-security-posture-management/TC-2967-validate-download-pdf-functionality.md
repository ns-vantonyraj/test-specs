---
schema_version: 1
id: TC-2967
title: Validate Download PDF functionality
product: Advanced Analytics
feature: NAA P2 Dashboard SaaS Security Posture Management - Compliance Dashboard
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
  - C2464016
  jira: []
---

## Objective

Validate Download PDF functionality

## Preconditions

- 1. Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Click on three dots on the top right corner of the dashboard | PDF file should get downloaded |
| 2 | Click on download | — |
| 3 | Select format as PDF | — |
| 4 | Click on Download | — |

## Expected Results

- PDF file should get downloaded

## Notes

Migrated from TestRail C2464016. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management - Compliance Dashboard.
