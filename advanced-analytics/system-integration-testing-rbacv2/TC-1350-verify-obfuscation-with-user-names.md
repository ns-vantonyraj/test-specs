---
schema_version: 1
id: TC-1350
title: Verify Obfuscation with User names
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
  - C2093870
  jira: []
---

## Objective

Verify Obfuscation with User names

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify that usernames are obfuscated | — |
| 2 | Attributes: act_user,aggregated_user,from_user,hostname,matched_username,owner,public,sender,shared,shared_credential_user,shared_with,to_user,ur_normalized,user,user_generated,user_id,user_key,user_name,User_SPACE_Name,userkey | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2093870. Source section: Looker functionality > System & Integration Testing > RBACv2.
