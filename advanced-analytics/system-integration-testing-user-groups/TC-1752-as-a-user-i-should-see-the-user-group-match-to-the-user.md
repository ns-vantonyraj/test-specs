---
schema_version: 1
id: TC-1752
title: As a user, I should see the user group match to the user name on Incident Events
product: Advanced Analytics
feature: System & Integration Testing User Groups
component: looker-integration
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2459660
  jira: []
---

## Objective

As a user, I should see the user group match to the user name on Incident Events

## Preconditions

- 1. Execute the following CURL command to generate User Group Data.
- 2. Ensure the user in the payload matches the user_id in the "ns_dev_tenant_1016"."usergroups" table
- 3. Run the Airflow job

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest payload for Incident event and ensure that the user in the payload matches the user_id in the "ns_dev_tenant_1016"."usergroups" table | usergroup should be populated from the usergroups table |

## Expected Results

- usergroup should be populated from the usergroups table

## Notes

Migrated from TestRail C2459660. Source section: Looker functionality > System & Integration Testing > User Groups.
