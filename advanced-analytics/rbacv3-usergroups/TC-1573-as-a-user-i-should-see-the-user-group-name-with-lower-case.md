---
schema_version: 1
id: TC-1573
title: As a user, I should see the user group name with lower case and capital letter combination works
  properly match in RBAC
product: Advanced Analytics
feature: RBACv3 Usergroups
component: looker-integration
owner: '@ns-mhirwani'
priority: P2
category:
- functional
tags:
- needs-steps
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2378505
  jira: []
---

## Objective

As a user, I should see the user group name with lower case and capital letter combination works properly match in RBAC

## Preconditions

- 1. Create us.deloitte.com/Practice Office/IT-Admins&Groups/US MFA Proccess group name and binding one user : 'alertuser1@netskope.com'
- 2. Check the Usergroupv2 staging table.
- 3. Setup the RBAC role and incdlue user group
- 4. check the RBAC function
- Ref: https://netskope.atlassian.net/browse/ENG-650703

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2378505. Source section: Looker functionality > System & Integration Testing > RBACv3 > Usergroups.
