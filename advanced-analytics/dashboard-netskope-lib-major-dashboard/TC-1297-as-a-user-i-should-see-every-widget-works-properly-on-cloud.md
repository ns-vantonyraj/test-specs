---
schema_version: 1
id: TC-1297
title: As a user, I should see every widget works properly on Cloud Risk Assessment - QBR without any
  error
product: Advanced Analytics
feature: Dashboard (Netskope Lib) Major Dashboard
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
  - C1985307
  jira: []
---

## Objective

As a user, I should see every widget works properly on Cloud Risk Assessment - QBR without any error

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the looker01dev VM instance on the data-qe GCP | — |
| 2 | Open the Cloud Risk Assessment Dashboard | — |
| 3 | Check the widget (Top AI Domains (Transactions Data)) | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C1985307. Source section: Looker functionality > Dashboard (Netskope Lib) > Major Dashboard.
