---
schema_version: 1
id: TC-1354
title: Verify Obfuscation with App/URL/destination
product: Advanced Analytics
feature: System & Integration Testing RBACv2
component: looker-integration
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
  - C2093874
  jira: []
---

## Objective

Verify Obfuscation with App/URL/destination

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify that App/URL/destination fields like country, city etc. are obfuscated | — |
| 2 | Attributes: | — |
| 3 | app,appname,domain,instance_id,page,referer,site,url,web_url | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2093874. Source section: Looker functionality > System & Integration Testing > RBACv2.
