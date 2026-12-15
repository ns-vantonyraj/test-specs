---
schema_version: 1
id: TC-1762
title: As a user, I should see the User OU match to the user name on Client Status Events
product: Advanced Analytics
feature: System & Integration Testing User OU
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
  - C2459670
  jira: []
---

## Objective

As a user, I should see the User OU match to the user name on Client Status Events

## Preconditions

- 1. Execute the following CURL command to generate User Organization Data.
- 2. Ensure the user in the payload matches the user_id in the "ns_dev_tenant_1016"."userou" table
- 3. Run the Airflow job

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Create 3 events for Client Status payload with the following criteria: | 1. Data is ingested for Client Status Event 1 and contains organization_unit: "Netskope/Engineering/Data/NAA". |
| 2 | Ingest Client Status Event 1 (Valid organization_unit) | 2. Despite the empty string in the payload, the organization_unit field has been enriched to organization_unit: "Netskope/Engineering/Data/NAA" (picked from the "ns_dev_tenant_1016"."userou" table for the specified user). |
| 3 | Ingest Client Status Event 2 (Empty organization_unit) | 3. Despite the missing string in the payload, the organization_unit field has been enriched to organization_unit: "Netskope/Engineering/Data/NAA" (picked from the "ns_dev_tenant_1016"."userou" table for the specified user). |
| 4 | Ingest Client Status Event 3 (Missing organization_unit) | — |

## Expected Results

- 1. Data is ingested for Client Status Event 1 and contains organization_unit: "Netskope/Engineering/Data/NAA".
- 2. Despite the empty string in the payload, the organization_unit field has been enriched to organization_unit: "Netskope/Engineering/Data/NAA" (picked from the "ns_dev_tenant_1016"."userou" table for the specified user).
- 3. Despite the missing string in the payload, the organization_unit field has been enriched to organization_unit: "Netskope/Engineering/Data/NAA" (picked from the "ns_dev_tenant_1016"."userou" table for the specified user).

## Notes

Migrated from TestRail C2459670. Source section: Looker functionality > System & Integration Testing > User OU.
