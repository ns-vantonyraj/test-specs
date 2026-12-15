# Duplicate titles within a section

137 groups covering 358 cases — project 17 / suite 929

| verdict | groups | what it means |
|---|---:|---|
| merge | 6 | identical step text — one test recorded twice, or two branches of it |
| distinct | 105 | the steps differ — different tests sharing a careless title |
| no-content | 26 | no steps recorded — nothing to compare |

Report only — the listing below changes nothing. What was later retired from
the merge groups is recorded under **Decisions** at the end of this file.

## merge — 6 group(s)

Identical steps. Confirm one is redundant, then deprecate it with `superseded_by`.

| # | section | title | members |
|---:|---|---|---|
| 1 | Deprecated | Multiple attribute values in the same event | C2397745 (TC-1587) · deprecated<br>C2397755 (TC-1597) · deprecated<br>C2397765 (TC-1607) · deprecated |
| 2 | Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Application Activity Summary_Dashboard | Validate Data Discrepancy on Total Size of Files Uploaded/Downloaded widget | C2462390 (TC-2083) · manual-backlog<br>C2462394 (TC-2087) · manual-backlog |
| 3 | Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard | Validate Data Discrepancy on Inline Malware Blocks
widget | C2462567 (TC-2151) · manual-backlog<br>C2462585 (TC-2169) · manual-backlog |
| 4 | Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard | Validate Data Discrepancy on Users Affected
widget | C2462577 (TC-2161) · manual-backlog<br>C2462631 (TC-2215) · manual-backlog |
| 5 | Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events | Array-shaped dlp_data_identifiers folds into entity_name counts | C51096790 (TC-3621) · not-automatable<br>C51096797 (TC-3628) · not-automatable |
| 6 | Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events | usb_device column is parsed for incident events | C51096789 (TC-3620) · not-automatable<br>C51096796 (TC-3627) · not-automatable |

## distinct — 105 group(s)

Different steps. Give these distinct titles so `covers` stops looking ambiguous.

| # | section | title | members |
|---:|---|---|---|
| 1 | Deprecated | Previous Sensitivity Label ID | C2397741 (TC-1583) · deprecated<br>C2397751 (TC-1593) · deprecated<br>C2397761 (TC-1603) · deprecated |
| 2 | Deprecated | Previous Sensitivity Label Instance | C2397742 (TC-1584) · deprecated<br>C2397752 (TC-1594) · deprecated<br>C2397762 (TC-1604) · deprecated |
| 3 | Deprecated | Previous Sensitivity Label Name | C2397743 (TC-1585) · deprecated<br>C2397753 (TC-1595) · deprecated<br>C2397763 (TC-1605) · deprecated |
| 4 | Deprecated | Previous Sensitivity Label Vendor | C2397744 (TC-1586) · deprecated<br>C2397754 (TC-1596) · deprecated<br>C2397764 (TC-1606) · deprecated |
| 5 | Deprecated | Sensitivity Label Instance | C2397738 (TC-1580) · deprecated<br>C2397748 (TC-1590) · deprecated<br>C2397758 (TC-1600) · deprecated |
| 6 | Deprecated | Sensitivity Label Name | C2397739 (TC-1581) · deprecated<br>C2397749 (TC-1591) · deprecated<br>C2397759 (TC-1601) · deprecated |
| 7 | Deprecated | Sensitivity Label Vendor | C2397740 (TC-1582) · deprecated<br>C2397750 (TC-1592) · deprecated<br>C2397760 (TC-1602) · deprecated |
| 8 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under API protection Section | C1502483 (TC-1017) · automated<br>C51318593 (TC-3646) · automated<br>C51318878 (TC-3773) · manual-backlog |
| 9 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under Alert Section | C1502481 (TC-1015) · automated<br>C51318591 (TC-3644) · automated<br>C51318876 (TC-3771) · manual-backlog |
| 10 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under Anomaly Section | C1502482 (TC-1016) · automated<br>C51318592 (TC-3645) · automated<br>C51318877 (TC-3772) · manual-backlog |
| 11 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under Application Section | C1502484 (TC-1018) · automated<br>C51318594 (TC-3647) · automated<br>C51318925 (TC-3774) · manual-backlog |
| 12 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under File Section | C1502490 (TC-1022) · automated<br>C51318597 (TC-3649) · automated<br>C51318991 (TC-3777) · manual-backlog |
| 13 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under General Section | C1502491 (TC-1023) · automated<br>C51318598 (TC-3650) · automated<br>C51318992 (TC-3778) · manual-backlog |
| 14 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under IaaS CSA Section | C1502492 (TC-1024) · automated<br>C51318599 (TC-3651) · automated<br>C51318993 (TC-3779) · manual-backlog |
| 15 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under Legal Hold Section | C1502493 (TC-1025) · automated<br>C51318600 (TC-3652) · automated<br>C51318994 (TC-3780) · manual-backlog |
| 16 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under Malsite Section | C1502494 (TC-1026) · automated<br>C51318601 (TC-3653) · automated<br>C51318995 (TC-3781) · manual-backlog |
| 17 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under Malware Section | C1502495 (TC-1027) · automated<br>C51318602 (TC-3654) · automated<br>C51318996 (TC-3782) · manual-backlog |
| 18 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under Object Section | C1502497 (TC-1029) · automated<br>C51318604 (TC-3656) · automated<br>C51318998 (TC-3784) · manual-backlog |
| 19 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under Policy Section | C1502496 (TC-1028) · automated<br>C51318603 (TC-3655) · automated<br>C51318997 (TC-3783) · manual-backlog |
| 20 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under Quarantine Section | C1502498 (TC-1030) · automated<br>C51318605 (TC-3657) · automated<br>C51318999 (TC-3785) · manual-backlog |
| 21 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under User Section | C1502480 (TC-1014) · automated<br>C51318590 (TC-3643) · automated<br>C51318875 (TC-3770) · manual-backlog |
| 22 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Measures #Alerts | C1502499 (TC-1031) · automated<br>C51318616 (TC-3667) · automated<br>C51319010 (TC-3796) · manual-backlog |
| 23 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Measures #Applications | C1502500 (TC-1032) · automated<br>C51318617 (TC-3668) · automated<br>C51319011 (TC-3797) · manual-backlog |
| 24 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Measures #Users | C1502501 (TC-1033) · automated<br>C51318618 (TC-3669) · automated<br>C51319012 (TC-3798) · manual-backlog |
| 25 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Measures Sum Bytes Uploaded/Bytes Downloaded/Total | C1502502 (TC-1034) · automated<br>C51318630 (TC-3674) · automated<br>C51319017 (TC-3803) · manual-backlog |
| 26 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events  - Dimensions under User Section | C1502504 (TC-1035) · automated<br>C51318606 (TC-3658) · automated<br>C51319000 (TC-3786) · manual-backlog |
| 27 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - #Applications | C1502518 (TC-1045) · automated<br>C51318619 (TC-3670) · automated<br>C51319013 (TC-3799) · manual-backlog |
| 28 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - #Events | C1502519 (TC-1046) · automated<br>C51318620 (TC-3671) · automated<br>C51319014 (TC-3800) · manual-backlog |
| 29 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - #Users | C1502521 (TC-1048) · automated<br>C51318629 (TC-3673) · automated<br>C51319016 (TC-3802) · manual-backlog |
| 30 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - Dimensions under DLP Section | C1502509 (TC-1038) · automated<br>C51318608 (TC-3659) · automated<br>C51319002 (TC-3788) · manual-backlog |
| 31 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - Dimensions under File Section | C1502510 (TC-1039) · automated<br>C51318609 (TC-3660) · automated<br>C51319003 (TC-3789) · manual-backlog |
| 32 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - Dimensions under General Section | C1502511 (TC-1040) · automated<br>C51318610 (TC-3661) · automated<br>C51319004 (TC-3790) · manual-backlog |
| 33 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - Dimensions under Legal Hold Section | C2411450 (TC-1629) · manual-backlog<br>C51318611 (TC-3662) · automated<br>C51319005 (TC-3791) · manual-backlog |
| 34 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - Dimensions under Malware Section | C1502514 (TC-1041) · automated<br>C51318612 (TC-3663) · automated<br>C51319006 (TC-3792) · manual-backlog |
| 35 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - Dimensions under Object Section | C1502515 (TC-1042) · automated<br>C51318613 (TC-3664) · automated<br>C51319007 (TC-3793) · manual-backlog |
| 36 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - Dimensions under Policy Section | C1502516 (TC-1043) · automated<br>C51318614 (TC-3665) · automated<br>C51319008 (TC-3794) · manual-backlog |
| 37 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - Dimensions under Quarantine Section | C1502517 (TC-1044) · automated<br>C51318615 (TC-3666) · automated<br>C51319009 (TC-3795) · manual-backlog |
| 38 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - Sum File Size | C1502520 (TC-1047) · automated<br>C51318628 (TC-3672) · automated<br>C51319015 (TC-3801) · manual-backlog |
| 39 | Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events | Attributes under Application Section | C1502632 (TC-1157) · automated<br>C51318632 (TC-3676) · automated<br>C51319019 (TC-3805) · manual-backlog |
| 40 | Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events | Attributes under General Section - 1 | C1502636 (TC-1160) · automated<br>C51318635 (TC-3678) · automated<br>C51319022 (TC-3808) · manual-backlog |
| 41 | Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events | Attributes under Policy section | C1502635 (TC-1159) · automated<br>C51318634 (TC-3677) · automated<br>C51319021 (TC-3807) · manual-backlog |
| 42 | Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events | Attributes under User Section | C1502631 (TC-1156) · automated<br>C51318631 (TC-3675) · automated<br>C51319018 (TC-3804) · manual-backlog |
| 43 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page Events - Measures - #Applications | C1502468 (TC-1002) · automated<br>C51318575 (TC-3635) · automated<br>C51318867 (TC-3762) · manual-backlog |
| 44 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page Events - Measures - #Blocked Events | C1502469 (TC-1003) · automated<br>C51318583 (TC-3636) · automated<br>C51318868 (TC-3763) · manual-backlog |
| 45 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page Events - Measures - #Device Types | C1502470 (TC-1004) · automated<br>C51318584 (TC-3637) · automated<br>C51318869 (TC-3764) · manual-backlog |
| 46 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page Events - Measures - #Events | C1502471 (TC-1005) · automated<br>C51318585 (TC-3638) · automated<br>C51318870 (TC-3765) · manual-backlog |
| 47 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page Events - Measures - #HTTP Transactions | C1502472 (TC-1006) · automated<br>C51318586 (TC-3639) · automated<br>C51318871 (TC-3766) · manual-backlog |
| 48 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page Events - Measures - #Sessions | C1502473 (TC-1007) · automated<br>C51318587 (TC-3640) · automated<br>C51318872 (TC-3767) · manual-backlog |
| 49 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page Events - Measures - #Sites | C1502474 (TC-1008) · automated<br>C51318588 (TC-3641) · automated<br>C51318873 (TC-3768) · manual-backlog |
| 50 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page Events - Measures - #Users | C1502475 (TC-1009) · automated<br>C51318589 (TC-3642) · automated<br>C51318874 (TC-3769) · manual-backlog |
| 51 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page events, User related dimensions | C1502464 (TC-1000) · automated<br>C51318573 (TC-3633) · automated<br>C51318865 (TC-3760) · manual-backlog |
| 52 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | Alerts Double ranks - 	 alr-domain-filetype-objects | C1502544 (TC-1071) · automated<br>C51318641 (TC-3683) · automated<br>C51319029 (TC-3814) · manual-backlog |
| 53 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | Alerts Double ranks - 	 alr-rule-policy-bytes-rule | C1502547 (TC-1074) · automated<br>C51318644 (TC-3686) · automated<br>C51319032 (TC-3817) · manual-backlog |
| 54 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | Alerts Double ranks - 	 alr-src-site-http-src | C1502548 (TC-1075) · automated<br>C51318660 (TC-3687) · automated<br>C51319033 (TC-3818) · manual-backlog |
| 55 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | Alerts Double ranks -  	 alr-dst-dlp-device-dst | C1502545 (TC-1072) · automated<br>C51318642 (TC-3684) · automated<br>C51319030 (TC-3815) · manual-backlog |
| 56 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | Alerts Double ranks -  	 alr-org-policy-sessions-policy | C1502546 (TC-1073) · automated<br>C51318643 (TC-3685) · automated<br>C51319031 (TC-3816) · manual-backlog |
| 57 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | Alerts Double ranks -  alr-app-user-alert-alert | C1502543 (TC-1070) · automated<br>C51318640 (TC-3682) · automated<br>C51319028 (TC-3813) · manual-backlog |
| 58 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | Alerts Double ranks - alr-action-category-app-category | C1502541 (TC-1068) · automated<br>C51318638 (TC-3680) · automated<br>C51319026 (TC-3811) · manual-backlog |
| 59 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | Alerts Double ranks - alr-activity-objname-blocked-activity | C1502542 (TC-1069) · automated<br>C51318639 (TC-3681) · automated<br>C51319027 (TC-3812) · manual-backlog |
| 60 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | action-file-fsize-fsize | C1502583 (TC-1110) · automated<br>C51319130 (TC-3853) · manual-backlog<br>C51319393 (TC-3865) · automated |
| 61 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | app-users-events-appuse | C1502584 (TC-1111) · automated<br>C51319132 (TC-3855) · manual-backlog<br>C51319395 (TC-3867) · automated |
| 62 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | appins-act-session-act | C1502585 (TC-1112) · automated<br>C51319134 (TC-3857) · manual-backlog<br>C51319397 (TC-3869) · automated |
| 63 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | category-dlp-objects-category | C1502586 (TC-1113) · automated<br>C51319136 (TC-3859) · manual-backlog<br>C51319399 (TC-3871) · automated |
| 64 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | obj-app-device-app | C1502587 (TC-1114) · automated<br>C51319138 (TC-3861) · manual-backlog<br>C51319401 (TC-3873) · automated |
| 65 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | ou-site-instance-ou | C1502588 (TC-1115) · automated<br>C51319140 (TC-3863) · manual-backlog<br>C51319403 (TC-3875) · automated |
| 66 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | policy-dlprule-rulecnt-rulecnt | C1502589 (TC-1116) · automated<br>C51319141 (TC-3864) · manual-backlog<br>C51319404 (TC-3876) · automated |
| 67 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | Action-total_packets-Protocol | C1502569 (TC-1096) · automated<br>C51318718 (TC-3709) · automated<br>C51319117 (TC-3840) · manual-backlog |
| 68 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | App-Events-User | C1502570 (TC-1097) · automated<br>C51318720 (TC-3711) · automated<br>C51319119 (TC-3842) · manual-backlog |
| 69 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | Domain-Devices-Tunnel | C1502572 (TC-1099) · automated<br>C51318724 (TC-3715) · automated<br>C51319123 (TC-3846) · manual-backlog |
| 70 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | User-App-IP protocol | C1502576 (TC-1103) · automated<br>C51318745 (TC-3721) · automated<br>C51319129 (TC-3852) · manual-backlog |
| 71 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | category-packetsrec-user | C1502571 (TC-1098) · automated<br>C51318722 (TC-3713) · automated<br>C51319121 (TC-3844) · manual-backlog |
| 72 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | ou-users-policy | C1502573 (TC-1100) · automated<br>C51318726 (TC-3717) · automated<br>C51319125 (TC-3848) · manual-backlog |
| 73 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | policy-packetssent-os | C1502574 (TC-1101) · automated<br>C51318727 (TC-3718) · automated<br>C51319126 (TC-3849) · manual-backlog |
| 74 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | src-networksessions-app | C1502575 (TC-1102) · automated<br>C51318744 (TC-3720) · automated<br>C51319128 (TC-3851) · manual-backlog |
| 75 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Pivot Ranks | App-Events-Dest | C1502549 (TC-1076) · automated<br>C51318685 (TC-3690) · automated<br>C51319036 (TC-3821) · manual-backlog |
| 76 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Pivot Ranks | Category-App-User | C1502550 (TC-1077) · automated<br>C51318687 (TC-3692) · automated<br>C51319038 (TC-3823) · manual-backlog |
| 77 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Pivot Ranks | Dest-Blocked-App | C1502551 (TC-1078) · automated<br>C51318689 (TC-3694) · automated<br>C51319040 (TC-3825) · manual-backlog |
| 78 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Pivot Ranks | domain-devicetype-os | C1502552 (TC-1079) · automated<br>C51318691 (TC-3696) · automated<br>C51319042 (TC-3827) · manual-backlog |
| 79 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Pivot Ranks | ou-sessions-traffictype | C1502553 (TC-1080) · automated<br>C51318693 (TC-3698) · automated<br>C51319044 (TC-3829) · manual-backlog |
| 80 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Pivot Ranks | site-user-src | C1502554 (TC-1081) · automated<br>C51318709 (TC-3700) · automated<br>C51319077 (TC-3831) · manual-backlog |
| 81 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Pivot Ranks | src-totalbytes-apptype | C1502555 (TC-1082) · automated<br>C51318711 (TC-3702) · automated<br>C51319079 (TC-3833) · manual-backlog |
| 82 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Pivot Ranks | user-sites-device | C1502556 (TC-1083) · automated<br>C51318713 (TC-3704) · automated<br>C51319112 (TC-3835) · manual-backlog |
| 83 | Deprecated | Sensitivity Label ID | C2397737 (TC-1579) · deprecated<br>C2397747 (TC-1589) · deprecated |
| 84 | Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard | Validate Filters on the explorer of Inline Malware Blocks
widget | C2462568 (TC-2152) · manual-backlog<br>C2462586 (TC-2170) · manual-backlog |
| 85 | Looker functionality > Events > Data Collections | As a user, I should see the Applications Events shows on the Looker Explorer | C1951531 (TC-1218) · automated<br>C1981483 (TC-1219) · automated |
| 86 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under Destination Section | C1502488 (TC-1020) · automated<br>C51318990 (TC-3776) · manual-backlog |
| 87 | Looker functionality > Events > Data Collections > The Major Data Collections > Application Events | App Events - Dimensions under Alert Section | C1502505 (TC-1036) · automated<br>C51319001 (TC-3787) · manual-backlog |
| 88 | Looker functionality > Events > Data Collections > The Major Data Collections > Cloud Firewall events a.k.a CFW events | Attributes under Destination Section | C1502652 (TC-1175) · automated<br>C51318748 (TC-3724) · automated |
| 89 | Looker functionality > Events > Data Collections > The Major Data Collections > Cloud Firewall events a.k.a CFW events | Attributes under General Section - 1 | C1502655 (TC-1177) · automated<br>C51318750 (TC-3726) · automated |
| 90 | Looker functionality > Events > Data Collections > The Major Data Collections > Cloud Firewall events a.k.a CFW events | Attributes under Policy section | C1502654 (TC-1176) · automated<br>C51318749 (TC-3725) · automated |
| 91 | Looker functionality > Events > Data Collections > The Major Data Collections > Cloud Firewall events a.k.a CFW events | Attributes under User Section | C1502650 (TC-1173) · automated<br>C51318746 (TC-3722) · automated |
| 92 | Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events | DLP fingerprint dimensions are queryable for incident events | C51096788 (TC-3619) · not-automatable<br>C51096795 (TC-3626) · not-automatable |
| 93 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page events - Src/Dst Country, zipcode, sum_total_bytes | C1502479 (TC-1013) · automated<br>C51318758 (TC-3734) · automated |
| 94 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page events - SrcIP & DstIP | C1502478 (TC-1012) · automated<br>C51318757 (TC-3733) · automated |
| 95 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | src-rule-users-src | C1502590 (TC-1117) · automated<br>C51319406 (TC-3878) · automated |
| 96 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | user-dst-app-dst | C1502591 (TC-1118) · automated<br>C51319408 (TC-3880) · automated |
| 97 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks | App-Event-Action | C1502603 (TC-1130) · automated<br>C51318768 (TC-3744) · automated |
| 98 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks | action-totalbytes-app | C1502602 (TC-1129) · automated<br>C51318767 (TC-3743) · automated |
| 99 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks | domain-app-policy | C1502604 (TC-1131) · automated<br>C51318769 (TC-3745) · automated |
| 100 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks | org-blocked-policy | C1502605 (TC-1132) · automated<br>C51318788 (TC-3746) · automated |
| 101 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks | policy-#users-accessmethod | C1502606 (TC-1133) · automated<br>C51318789 (TC-3747) · automated |
| 102 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks | site-#devicetypes-users | C1502607 (TC-1134) · automated<br>C51318790 (TC-3748) · automated |
| 103 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks | src_country-totalpackets-ipprotocol | C1502608 (TC-1135) · automated<br>C51318791 (TC-3749) · automated |
| 104 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks | users-#events-netskopepop | C1502609 (TC-1136) · automated<br>C51318792 (TC-3750) · automated |
| 105 | Microsoft Information Protection > MIP Data | Encryption Status | C2397736 (TC-1578) · automated<br>C2397746 (TC-1588) · automated |

## no-content — 26 group(s)

No steps anywhere in the group. Decide whether each is stale or merely undocumented.

| # | section | title | members |
|---:|---|---|---|
| 1 | Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events | Attributes under General Section - 2 | C1502637 (TC-1161) · automated<br>C51318636 (TC-3679) · automated<br>C51319023 (TC-3809) · manual-backlog |
| 2 | Looker functionality > Events > Data Collections > The Major Data Collections > Alerts | Alerts - Dimensions under Compromised Section | C51318595 (TC-3648) · automated<br>C51318926 (TC-3775) · manual-backlog |
| 3 | Looker functionality > Events > Data Collections > The Major Data Collections > Page Events | Page events - Application & Application CCI related Dimensions | C51318574 (TC-3634) · automated<br>C51318866 (TC-3761) · manual-backlog |
| 4 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | action-http-user | C51318661 (TC-3688) · automated<br>C51319034 (TC-3819) · manual-backlog |
| 5 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | activity-devices-os | C51318662 (TC-3689) · automated<br>C51319035 (TC-3820) · manual-backlog |
| 6 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | app-alerts-user | C51318686 (TC-3691) · automated<br>C51319037 (TC-3822) · manual-backlog |
| 7 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | appinstance-users-alerttype | C51318688 (TC-3693) · automated<br>C51319039 (TC-3824) · manual-backlog |
| 8 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | category-filesize-ou | C51318690 (TC-3695) · automated<br>C51319041 (TC-3826) · manual-backlog |
| 9 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | destcountry-blocked-anomalytype | C51318692 (TC-3697) · automated<br>C51319043 (TC-3828) · manual-backlog |
| 10 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | dlprule-objects-filetype | C51318701 (TC-3699) · automated<br>C51319076 (TC-3830) · manual-backlog |
| 11 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | objname-bytesdownload-action | C51318710 (TC-3701) · automated<br>C51319078 (TC-3832) · manual-backlog |
| 12 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | ou-dlprule-policy | C51318712 (TC-3703) · automated<br>C51319111 (TC-3834) · manual-backlog |
| 13 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | site-app-user | C51318714 (TC-3705) · automated<br>C51319113 (TC-3836) · manual-backlog |
| 14 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | src-totalbytes-alertname | C51318715 (TC-3706) · automated<br>C51319114 (TC-3837) · manual-backlog |
| 15 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks | users-sessions-app | C51318716 (TC-3707) · automated<br>C51319115 (TC-3838) · manual-backlog |
| 16 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | App-Events-UserIP | C51319133 (TC-3856) · manual-backlog<br>C51319396 (TC-3868) · automated |
| 17 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | activity-devices-os | C51319131 (TC-3854) · manual-backlog<br>C51319394 (TC-3866) · automated |
| 18 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | appins-users-activity | C51319135 (TC-3858) · manual-backlog<br>C51319398 (TC-3870) · automated |
| 19 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | category-sessions-user | C51319137 (TC-3860) · manual-backlog<br>C51319400 (TC-3872) · automated |
| 20 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks | dest-objects-user | C51319139 (TC-3862) · manual-backlog<br>C51319402 (TC-3874) · automated |
| 21 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | nap-org-user-devices-devices | C51318717 (TC-3708) · automated<br>C51319116 (TC-3839) · manual-backlog |
| 22 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | npa-action-policy-policy | C51318719 (TC-3710) · automated<br>C51319118 (TC-3841) · manual-backlog |
| 23 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | npa-app-users-events-user | C51318721 (TC-3712) · automated<br>C51319120 (TC-3843) · manual-backlog |
| 24 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | npa-category-app-blocked-cate | C51318723 (TC-3714) · automated<br>C51319122 (TC-3845) · manual-backlog |
| 25 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | npa-category-src-src | C51318725 (TC-3716) · automated<br>C51319124 (TC-3847) · manual-backlog |
| 26 | Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks | npa-domain-site-user-domain-site | C51318743 (TC-3719) · automated<br>C51319127 (TC-3850) · manual-backlog |

## Decisions — 2026-12-15

The six merge groups above were retired with `rail2git supersede`. No TestRail
access was needed to decide: within a merge group the steps and the title are
identical, so a later TestRail id is a copy of the earlier one. **The earliest
case survives; every later case in the group is retired into it.**

| group | survivor | retired | how |
|---:|---|---|---|
| 1 | C2397745 (TC-1587) | C2397755 (TC-1597), C2397765 (TC-1607) | already deprecated — `superseded_by` added, reason and date kept |
| 2 | C2462390 (TC-2083) | C2462394 (TC-2087) | deprecated as duplicate |
| 3 | C2462567 (TC-2151) | C2462585 (TC-2169) | deprecated as duplicate |
| 4 | C2462577 (TC-2161) | C2462631 (TC-2215) | deprecated as duplicate |
| 5 | C51096790 (TC-3621) | C51096797 (TC-3628) | deprecated as duplicate |
| 6 | C51096789 (TC-3620) | C51096796 (TC-3627) | deprecated as duplicate |

A retired spec stays in the store with `automation_status: deprecated` and
`deprecated.superseded_by` naming the survivor, so nothing is lost and the link
is machine-readable. If a group turns out to hold two genuinely different
tests, revert the one commit and give them distinct titles instead.

The 105 `distinct` and 26 `no-content` groups are untouched: distinct steps mean
two real tests that need two titles, and no-content cases have nothing to
compare until steps are recorded (tracked by the `needs-steps` tag).
