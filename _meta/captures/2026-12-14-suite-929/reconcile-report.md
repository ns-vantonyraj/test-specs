# Reconcile report

Suite: project 17 / suite 929  ·  cases: 2900  ·  tests indexed: 5491

| bucket | count | meaning |
|---|---:|---|
| matched | 668 | bound to code and flagged automated |
| flag_updates | 13 | bound to code, TestRail flags say otherwise |
| coverage_gap | 2164 | automatable, nothing binds it |
| coverage_manual | 41 | not automatable, nothing binds it |
| reverse_orphans | 14 | flagged automated, nothing binds it |
| duplicates | 12 | one case bound by more than one test |
| orphan_ids | 2866 | code binds a case TestRail does not know |
| suggestions | 200 | title similarity only — review, never applied |

## Duplicates

| case | tests |
|---|---|
| C1502674 | `data_qe/tests/raven_tests/raven_incidents_tests.py::TestIncidentEndToEnd::test_incident_object_policy`<br>`data_qe/tests/raven_tests/raven_incidents_tests.py::TestIncidentEndToEnd::test_incident_object` |
| C1502675 | `data_qe/tests/raven_tests/raven_incidents_tests.py::TestIncidentEndToEnd::test_incident_object_policy`<br>`data_qe/tests/raven_tests/raven_incidents_tests.py::TestIncidentEndToEnd::test_incident_policy` |
| C2077545 | `data_qe/tests/raven_tests/raven_app_tests.py::TestRavenEndToEnd::test_app_gateway`<br>`data_qe/tests/raven_tests/raven_alerts_tests.py::TestRavenEndToEnd::test_alert_gateway` |
| C2197931 | `data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_app_rbac_scope_user`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_cfw_rbac_scope_user`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_network_rbac_scope_user`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_devices_rbac_scope_user`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_alert_rbac_scope_user`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_page_rbac_scope_user`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_incidents_rbac_scope_user`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_epdlp_rbac_scope_user`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_txn_rbac_scope_user` |
| C2197934 | `data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_app_rbac_scope_usergroup`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_cfw_rbac_scope_usergroup`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_network_rbac_scope_usergroup`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_devices_rbac_scope_usergroup`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_alert_rbac_scope_usergroup`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_page_rbac_scope_usergroup`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_incidents_rbac_scope_usergroup`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_epdlp_rbac_scope_usergroup`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_txn_rbac_scope_usergroup` |
| C2197942 | `data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_cfw_rbac_scope_ou`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_network_rbac_scope_ou`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_alert_rbac_scope_ou`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_page_rbac_scope_ou`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_incidents_rbac_scope_ou` |
| C2197943 | `data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_cfw_rbac_scope_freeform_query`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_network_rbac_scope_freeform_query`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_alert_rbac_scope_freeform_query`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_page_rbac_scope_freeform_query`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_incidents_rbac_scope_freeform_query`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_epdlp_rbac_scope_freeform_query`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_txn_rbac_scope_freeform_query` |
| C2456823 | `data_qe/tests/raven_tests/raven_test_naa_provisioner.py::TestNAAProvisionerNewTenant::test_naa_provisioner_feature_flag_cycle`<br>`data_qe/tests/raven_tests/raven_test_naa_provisioner.py::TestNAAProvisionerExistingTenant::test_naa_feature_flag_enable_existing_tenant` |
| C49033458 | `data_qe/tests/raven_tests/raven_sku_retention_overage_check.py::TestSkuRetentionOverage::test_no_rows_past_retention_window`<br>`data_qe/tests/raven_tests/raven_sku_deletion_retention.py::TestSkuDeletionRetention::test_seed_dlp_incident_new` |
| C49033459 | `data_qe/tests/raven_tests/raven_sku_retention_overage_check.py::TestSkuRetentionOverage::test_no_rows_past_retention_window`<br>`data_qe/tests/raven_tests/raven_sku_deletion_retention.py::TestSkuDeletionRetentionClientStatus::test_seed_client_status_staging` |
| C49033460 | `data_qe/tests/raven_tests/raven_sku_retention_overage_check.py::TestSkuRetentionOverage::test_no_rows_past_retention_window`<br>`data_qe/tests/raven_tests/raven_sku_deletion_retention.py::TestSkuDeletionRetentionAig::test_seed_aig` |
| C50046141 | `data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_app_rbac_scope_user`<br>`data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_app_rbac_scope_usergroup` |

## Reverse orphans (flagged automated, no binding)

- C51595871
- C51596475
- C51596476
- C51596477
- C51669555
- C51669556
- C51669557
- C51669558
- C51669559
- C51669560
- C51669561
- C51669562
- C51669563
- C51669564

## Suggested bindings (title similarity — review only)

| case | test | score | shared tokens |
|---|---|---:|---|
| C2093877 | `data_qe/tests/dem/alert/test_user_exp_score_alert.py::TestUserExpScoreAlert::test_create_alert_rule_with_scope_of_users` | 1.00 | scope, users |
| C2093881 | `data_qe/tests/enhanced_reports/er_rbacv3_tests.py::TestEREndToEnd::test_update_rbac_v3_user_organization_unit_scope_for_events` | 1.00 | organization, scope, unit |
| C2093896 | `data_qe/tests/raven_tests/dashboard_tests/ai_usage_dashboard_test.py::TestAIUsageDashboardWidgets::test_ai_websites_page_events_data_widget` | 1.00 | events, page |
| C2093897 | `data_qe/tests/raven_tests/dashboard_tests/ai_usage_dashboard_test.py::TestAIUsageDashboardWidgets::test_ai_usage_trend_app_events_widget` | 1.00 | app, events |
| C2093898 | `data_qe/tests/raven_tests/dashboard_tests/insider_threat_dashboard_test.py::TestInsiderThreatDashboardWidgets::test_users_with_malware_alerts_widget` | 1.00 | alerts |
| C2093899 | `data_qe/tests/adem_user_overview/test_get_events.py::TestGetEventsAPI::test_get_events_for_network_eventtypes` | 1.00 | events, network |
| C2492654 | `data_qe/tests/raven_tests/dashboard_tests/security_operations_analyst_dashboard_test.py::TestSecurityOperationsAnalystDashboardWidgets::test_total_ueba_alerts_widget` | 1.00 | alerts, ueba |
| C51319014 | `data_qe/tests/raven_tests/dashboard_tests/ai_usage_dashboard_test.py::TestAIUsageDashboardWidgets::test_ai_usage_trend_app_events_widget` | 1.00 | app, events |
| C51319016 | `data_qe/tests/raven_tests/raven_ranks_tests.py::TestRavenEndToEnd::test_page_ranks_app_users_events_app` | 1.00 | app, events, users |
| C51319025 | `data_qe/tests/raven_tests/raven_aig_tests.py::TestAigEventsEndToEnd::test_aig_events_ai_provider_dimensions` | 1.00 | dimensions |
| C51319111 | `data_qe/tests/raven_tests/raven_ranks_tests.py::TestRavenEndToEnd::test_app_ranks_policy_dlprule_rulecnt_rulecnt` | 1.00 | dlprule, policy |
| C51319119 | `data_qe/tests/raven_tests/raven_cfw_ranks_tests.py::TestCFWRanksEndToEnd::test_cfw_ranks_app_user_events_user` | 1.00 | app, events, user |
| C51319125 | `data_qe/tests/raven_tests/dashboard_tests/coaching_policy_dashboard_test.py::TestCoachingPolicyWidgets::test_of_users_triggering_the_policy_widget` | 1.00 | policy, users |
| C51319130 | `data_qe/tests/raven_tests/raven_ranks_tests.py::TestRavenEndToEnd::test_app_ranks_action_file_fsize_fsize` | 1.00 | action, file, fsize |
| C51319132 | `data_qe/tests/raven_tests/raven_ranks_tests.py::TestRavenEndToEnd::test_app_ranks_app_users_events_appuse` | 1.00 | app, appuse, events, users |
| C51319134 | `data_qe/tests/raven_tests/raven_ranks_tests.py::TestRavenEndToEnd::test_app_ranks_appins_act_session_act` | 1.00 | act, appins, session |
| C51319136 | `data_qe/tests/raven_tests/raven_ranks_tests.py::TestRavenEndToEnd::test_app_ranks_category_dlp_objects_category` | 1.00 | category, dlp, objects |
| C51319138 | `data_qe/tests/raven_tests/raven_ranks_tests.py::TestRavenEndToEnd::test_app_ranks_obj_app_device_app` | 1.00 | app, device, obj |
| C51319140 | `data_qe/tests/raven_tests/raven_ranks_tests.py::TestRavenEndToEnd::test_app_ranks_ou_site_instance_ou` | 1.00 | instance, site |
| C51319141 | `data_qe/tests/raven_tests/raven_ranks_tests.py::TestRavenEndToEnd::test_app_ranks_policy_dlprule_rulecnt_rulecnt` | 1.00 | dlprule, policy, rulecnt |

## Orphan case ids

- C342341 at `data_qe/tests/ui/test_navigation.py:22` (decorator)
- C342342 at `data_qe/tests/ui/test_navigation.py:38` (decorator)
- C342343 at `data_qe/tests/ui/test_navigation.py:53` (decorator)
- C342344 at `data_qe/tests/ui/test_navigation.py:68` (decorator)
- C342345 at `data_qe/tests/ui/test_navigation.py:83` (decorator)
- C342346 at `data_qe/tests/ui/test_navigation.py:98` (decorator)
- C342347 at `data_qe/tests/ui/test_navigation.py:113` (decorator)
- C2268232 at `data_qe/tests/enrichment_crawler/test_pops_crawler.py:86` (decorator)
- C2268233 at `data_qe/tests/enrichment_crawler/test_pops_crawler.py:111` (decorator)
- C2268234 at `data_qe/tests/enrichment_crawler/test_pops_crawler.py:135` (decorator)
- C2268235 at `data_qe/tests/enrichment_crawler/test_pops_crawler.py:168` (decorator)
- C2186284 at `data_qe/tests/enrichment_crawler/test_scim_custom_attrs.py:69` (decorator)
- C2186285 at `data_qe/tests/enrichment_crawler/test_scim_custom_attrs.py:92` (decorator)
- C1967295 at `data_qe/tests/enrichment_crawler/test_enrichment_deprovision.py:545` (decorator)
- C1967306 at `data_qe/tests/enrichment_crawler/test_enrichment_deprovision.py:658` (decorator)
- C2094284 at `data_qe/tests/enrichment_crawler/test_enrichment_deprovision.py:717` (decorator)
- C2186272 at `data_qe/tests/enrichment_crawler/test_scim_custom_attrs_e2e.py:117` (decorator)
- C2186291 at `data_qe/tests/enrichment_crawler/test_scim_custom_attrs_e2e.py:164` (decorator)
- C2186273 at `data_qe/tests/enrichment_crawler/test_scim_custom_attrs_e2e.py:242` (decorator)
- C2186283 at `data_qe/tests/enrichment_crawler/test_scim_custom_attrs_e2e.py:242` (decorator)
