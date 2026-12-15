---
schema_version: 1
id: TC-1627
title: App Events - Dimensions under Application CCI Section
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
  - C2411448
  jira: []
---

## Objective

App Events - Dimensions under Application CCI Section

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
| 4 | Check the Application CCI related dimensions | — |
| 5 | a. Access Logs | — |
| 6 | b. Access Other Apps | — |
| 7 | c. Action Based Authentication | — |
| 8 | d. AI risk regulations and compliance | — |
| 9 | e. Allow Classify Data | — |
| 10 | f. Allow Download Data | — |
| 11 | g. Allow Proxy | — |
| 12 | h. Anonymous Sharing | — |
| 13 | i. Application Deprecated (Yes/No) | — |
| 14 | j. Application Description | — |
| 15 | k. Application Not SaaS (Yes/No) | — |
| 16 | l. Application Type | — |
| 17 | m. Audit Logs | — |
| 18 | n. Backup User Data | — |
| 19 | o. Business Risk | — |
| 20 | p. CC Signup | — |
| 21 | q. CCI Application Category | — |
| 22 | r. Compliance Certification | — |
| 23 | s. Contacts Data | — |
| 24 | t. Cookies 3rd Party | — |
| 25 | u. CSP Hosting Providers | — |
| 26 | v. Custom Tags | — |
| 27 | w. Customer data for learning | — |
| 28 | x. Data sharing with GenAI vendor | — |
| 29 | y. Datacenter Certification | — |
| 30 | z. Device Based Access | — |
| 31 | aa. Disable GenAI | — |
| 32 | ab. Dispersed Datacenter | — |
| 33 | ac. Domains | — |
| 34 | ad. Encrypt At Rest | — |
| 35 | ae. Encrypt In Transit | — |
| 36 | af.  Encrypt Tenant Managed Key | — |
| 37 | ag. Erase Customer Data | — |
| 38 | ah. File Capacity | — |
| 39 | ai. File Sharing | — |
| 40 | aj. GDPR Level | — |
| 41 | ak. GenAI usage policy | — |
| 42 | al. Hosting Location | — |
| 43 | am. Is Weak Cipher | — |
| 44 | an. Multi Fact Authentication | — |
| 45 | ao. Multi Tenancy Support | — |
| 46 | ap. Published DR Plan | — |
| 47 | aq. Recent Breach | — |
| 48 | ar. Role Based Access | — |
| 49 | as. Sanctioned (Yes/No) | — |
| 50 | at. Secure Pass Policy | — |
| 51 | au. Security assessment of GenAI vendor | — |
| 52 | av. Security Headers | — |
| 53 | aw. Sharing Personal Info 3rd Party | — |
| 54 | ax. Source IP Enforcement | — |
| 55 | ay. Security Headers | — |
| 56 | az. SPF | — |
| 57 | ba. SSO | — |
| 58 | bb. Status Report | — |
| 59 | bc. System Operations | — |
| 60 | bd. Tenant isolation or private instance for GenAI | — |
| 61 | be. Treat Classify Data | — |
| 62 | bf. Upgrade Notification | — |
| 63 | bi. User Audit Logs | — |
| 64 | bj. Uses GenAI | — |
| 65 | bk. Vulnerability Exploit | — |
| 66 | bl. Weak Algorithm Keysize | — |
| 67 | bm. Weak Cipher Suites | — |
| 68 | bn. Who Owns Data | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2411448. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
