---
schema_version: 1
id: TC-1628
title: App Events - Dimensions under Application Specific Section
product: Advanced Analytics
feature: The Major Data Collections Application Events
component: looker-events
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
  - C2411449
  jira: []
---

## Objective

App Events - Dimensions under Application Specific Section

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open the Explorer | — |
| 3 | Go to Application Event | — |
| 4 | Check the Application Specific related dimensions | — |
| 5 | a. API Subcommand | — |
| 6 | b. Box Role | — |
| 7 | c. Box User Role | — |
| 8 | d. Dropbox Session ID | — |
| 9 | e. Google Apps Scopes | — |
| 10 | f. Salesforce Login Type | — |
| 11 | g. Salesforce Login URL | — |
| 12 | h. Slack Channel | — |
| 13 | i. Slack Enterprise | — |
| 14 | j. Slack Enterprise ID | — |
| 15 | k. Slack Team | — |
| 16 | l. Slack Workspace | — |
| 17 | m. Slack Workspace ID | — |
| 18 | n. Workplace Sub Type | — |
| 19 | o. Workplace Violating User | — |
| 20 | p. Workplace Violating User Type | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2411449. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
