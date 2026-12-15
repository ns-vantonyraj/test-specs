---
schema_version: 1
id: TC-3504
title: AIG Dashboard - Widgets data correctness and visualisation validation
product: Advanced Analytics
feature: The Major Data Collections AI Gateway
component: looker-events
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
  - C48664445
  jira: []
---

## Objective

AIG Dashboard - Widgets data correctness and visualisation validation

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Generate AIG v2 transaction events | Widgets: |
| 2 | Send event via EventForwarder gRPC OTLP to target environment | Total #API Calls |
| 3 | Wait for event to appear in Trino/Iceberg tables | Total Tokens Consumed |
| 4 | Go to AIG dashboard and validate all widgets render the data correctly. | Active Gateways |
| 5 | Validate no query or visualization appear for widgets. | Applied policis |
| 6 | — | API Calls Trend (Over Time) |
| 7 | — | Prompt Tokens |
| 8 | — | ResponseTokens |
| 9 | — | Total Tokens Consumed |
| 10 | — | API Calls per AI Provider |
| 11 | — | API Calls per Response Model |
| 12 | — | Requests by Action Taken |
| 13 | — | Policies Applied. |
| 14 | — | HTTP Status Code Distribution |
| 15 | — | Token Usage by Provider. |
| 16 | — | Active Gateways |
| 17 | — | Active Gateways and Versions |
| 18 | — | Rate-Limited Requests by Provider |

## Expected Results

- Widgets:
- Total #API Calls
- Total Tokens Consumed
- Active Gateways
- Applied policis
- API Calls Trend (Over Time)
- Prompt Tokens
- ResponseTokens
- Total Tokens Consumed
- API Calls per AI Provider
- API Calls per Response Model
- Requests by Action Taken
- Policies Applied.
- HTTP Status Code Distribution
- Token Usage by Provider.
- Active Gateways
- Active Gateways and Versions
- Rate-Limited Requests by Provider

## Notes

Migrated from TestRail C48664445. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > AI Gateway.
