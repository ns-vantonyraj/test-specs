---
schema_version: 1
id: TC-1353
title: Verify Obfuscation with File/Object names
product: Advanced Analytics
feature: System & Integration Testing RBACv2
component: looker-integration
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2093873
  jira: []
---

## Objective

Verify Obfuscation with File/Object names

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify that File/Object names are obfuscated | — |
| 2 | Attributes: | — |
| 3 | dlp_file,filePath,file_path,object,pathId,site,title | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2093873. Source section: Looker functionality > System & Integration Testing > RBACv2.
