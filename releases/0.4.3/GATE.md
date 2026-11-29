# Release gate: Netdryrun 0.4.3

Written by `scripts/release_gate.py` (see [RELEASING.md](../../RELEASING.md)). Do not edit by hand: rerun a layer, or record a decision in `accepted.json` or `review.md`.

**NOT CLEARED**: 1 BLOCKER check(s) failed.

**BLOCKER failures:**

- after-publish/latest-github: the GitHub latest release is v0.4.3 (notes pasted, marked latest)

**Other gaps:**

- the after-publish layer ran on 50f611e, which is not an ancestor of the static layer's 5131718

| Layer | Commit | Ran | Time | Result |
|---|---|---|---|---|
| [Layer 1: static](#layer-1-static) | `5131718752` | 2026-11-28 14:27:02 UTC | 4.5 min | 5 ACCEPTED, 23 PASS |
| [Layer 2: unit tests on every supported Python](#layer-2-unit-tests-on-every-supported-python) | `5131718752` | 2026-11-28 14:31:45 UTC | 53.5 min | 7 PASS |
| [Layer 4: mutation testing](#layer-4-mutation-testing) | `5131718752` | 2026-11-28 14:27:02 UTC | 193.5 min | 13 PASS |
| [Layer 5: live matrix on the built package](#layer-5-live-matrix-on-the-built-package) | `5131718752` | 2026-11-28 17:41:54 UTC | 294.2 min | 3 ACCEPTED, 63 PASS |
| [Layer 5b: acceptance from five angles](#layer-5b-acceptance-from-five-angles) | `5131718752` | 2026-11-28 22:39:14 UTC | 206.6 min | 46 PASS |
| [Layer 7: after-publish proof](#layer-7-after-publish-proof) | `50f611ed07` | 2026-11-29 07:00:52 UTC | 4.4 min | 1 ACCEPTED, 1 FAIL, 17 PASS |

## Layer 1: static

Commit `51317187529b7bed72652238e5fdd8b9f0618036` on `HEAD`; 2026-11-28 14:27:02 UTC; 4.5 min; Linux 6.18.58.1-microsoft-standard-WSL2 (x86_64); Python 3.10.12.

Tools: actionlint 1.7.7; ruff 0.17.3; shellcheck 0.8.0.

| Check | Severity | Result | Time | Notes |
|---|---|---|---|---|
| every src/netdryrun module is mutated or exempt with a reason (G1) | BLOCKER | **PASS** | 0.0 s | 13 mutated, 15 exempt |
| the committed corpus results ran on this verdict code (G3; stale ones run first in live) | MAJOR | **PASS** | 0.0 s | every corpus is fresh |
| ruff (config in pyproject.toml) | BLOCKER | **PASS** | 0.1 s | All checks passed! |
| actionlint on every workflow (with shellcheck) | BLOCKER | **PASS** | 0.2 s | clean |
| shellcheck, error level, 33 scripts | BLOCKER | **PASS** | 0.4 s | clean |
| shellcheck, warning level, 33 scripts | MAJOR | **PASS** | 0.4 s | clean |
| no empty ${{ }} in action.yml or workflows | BLOCKER | **PASS** | 0.0 s | none |
| public facts match the source (sync_facts.py --check) | BLOCKER | **PASS** | 0.5 s | facts: in sync (version 0.4.3, 0 problem(s)) |
| every surface names the platforms that shipped (surfaces_agree.py static) | BLOCKER | **PASS** | 0.1 s | surfaces static: agree (version 0.4.3, platforms eos, frr, junos, nxos, routeros, sonic, srlinux) |
| every version reference says 0.4.3 | BLOCKER | **PASS** | 0.1 s | 49 references agree |
| pyproject.toml declares Python 3.10 to 3.14, the versions tested | MAJOR | **PASS** | 0.0 s | requires-python and classifiers agree |
| every example has a documented expected result and exit code | MAJOR | **PASS** | 0.0 s | 13 examples |
| every shipped example passes `netdryrun validate` (preflight, no deploy) | BLOCKER | **PASS** | 1.2 s | 13 examples |
| every topology we ship is named ndr-* | BLOCKER | **PASS** | 0.0 s | 97 topologies |
| no retired public string outside the history (CHANGELOG, advisories, records) | BLOCKER | **PASS** | 0.0 s | none |
| no unexplained FAIL/UNKNOWN -> PASS against the base (fastfix_gate.py loosening) | MAJOR | **ACCEPTED** | 50.7 s | blocked only by 1 line(s) the historic record fastfix/historic/0.4.3.json waives (commits efae4fdafc) and 8 line(s) the gate-naming bridge drops for scripts/fastfix_cmdlog.py@f8d93ecbe443, scripts/fastfix_gate.py@a035930cfb1f, scripts/release_gate.py@715a7319217a, scripts/surfaces_agree.py@15990540b1e6, tests/fakes.py@9daf357ee940 and 81 line(s) the kind bridge drops for fastfix/allow/0.4.3-eos-agg.yml flip #1 (tests.test_driver_false_pass::test_eos_vrf_missing_from_answer_raises), fastfix/allow/0.4.3-eos-agg.yml flip #2 (tests.test_verdict_drivers::test_eos_routes_rules), fastfix/allow/0.4.3-eos-agg.yml flip #3 (tests.test_redteam::test_driver_case_does_not_pass[RT-0016-eos-leak-received-not-selected]), fastfix/allow/0.4.3-eos-agg.yml flip #4 (tests.test_redteam::test_driver_case_does_not_pass[RT-0025-eos-ospf6-never-matches]), fastfix/allow/0.4.3-eos-agg.yml flip #5 (tests.test_redteam::test_driver_case_does_not_pass[RT-0037-eos-unmapped-route-type-passes-present-false]), fastfix/allow/0.4.3-eos-agg.yml flip #8 (tests.test_verdict_drivers::test_eos_route_types[aggregate-aggregate]), fastfix/allow/0.4.3-eos-nonbgp.yml flip #1 (tests.test_driver_false_pass::test_eos_existing_vrf_without_the_route_is_a_real_absence), fastfix/allow/0.4.3-eos-nonbgp.yml flip #2 (tests.test_verdict_drivers::test_default_vrf_everywhere), fastfix/allow/0.4.3-eos-nonbgp.yml flip #3 (tests.test_verdict_drivers::test_eos_routes_commands), fastfix/allow/0.4.3-eos-nonbgp.yml flip #4 (tests.test_redteam::test_accepted_limits_are_published_and_still_behave_as_documented[RT-0056-eos-floating-static-not-selected]), fastfix/allow/0.4.3-eos-nonbgp.yml flip #5 (tests.test_redteam::test_accepted_limits_are_published_and_still_behave_as_documented[RT-0063-eos-ospf-default-behind-static]), fastfix/allow/0.4.3-frr-importchk.yml flip #3 (tests.test_frr_config_load::test_a_bridge_a_ceos_node_or_an_unreadable_host_before_an_frr_node_never_ends_the_scan), fastfix/allow/0.4.3-frr-importchk.yml flip #4 (tests.test_frr_config_load::test_a_bridge_has_no_boot_log_to_read), fastfix/allow/0.4.3-frr-importchk.yml flip #5 (tests.test_frr_config_load::test_a_clean_boot_still_passes), fastfix/allow/0.4.3-frr-importchk.yml flip #6 (tests.test_frr_config_load::test_a_driver_set_in_the_file_decides_that_a_node_is_frr), fastfix/allow/0.4.3-frr-importchk.yml flip #7 (tests.test_frr_config_load::test_a_node_whose_driver_is_unknown_is_read_too), fastfix/allow/0.4.3-frr-importchk.yml flip #8 (tests.test_frr_config_load::test_a_plain_host_with_an_unknown_driver_is_not_an_error), fastfix/allow/0.4.3-frr-importchk.yml flip #9 (tests.test_frr_config_load::test_a_rejected_line_on_any_frr_node_makes_the_run_an_error[False]), fastfix/allow/0.4.3-frr-importchk.yml flip #10 (tests.test_frr_config_load::test_a_rejected_line_on_any_frr_node_makes_the_run_an_error[True]), fastfix/allow/0.4.3-frr-importchk.yml flip #11 (tests.test_frr_config_load::test_an_applied_line_passes_the_run), fastfix/allow/0.4.3-frr-importchk.yml flip #12 (tests.test_frr_config_load::test_an_frr_log_with_no_sign_of_a_config_load_is_an_error), fastfix/allow/0.4.3-frr-importchk.yml flip #13 (tests.test_frr_config_load::test_an_unreadable_boot_log_is_an_error), fastfix/allow/0.4.3-frr-importchk.yml flip #14 (tests.test_frr_config_load::test_an_unreadable_running_config_or_file_keeps_the_error_and_says_why[conf]), fastfix/allow/0.4.3-frr-importchk.yml flip #15 (tests.test_frr_config_load::test_an_unreadable_running_config_or_file_keeps_the_error_and_says_why[running]), fastfix/allow/0.4.3-frr-importchk.yml flip #16 (tests.test_frr_config_load::test_an_unreadable_running_config_without_a_reason_says_so), fastfix/allow/0.4.3-frr-importchk.yml flip #17 (tests.test_frr_config_load::test_no_running_config_is_read_without_a_failure_to_communicate), fastfix/allow/0.4.3-frr-importchk.yml flip #18 (tests.test_frr_config_load::test_only_frr_nodes_are_read), fastfix/allow/0.4.3-frr-importchk.yml flip #19 (tests.test_frr_config_load::test_only_the_daemons_that_answered_failure_to_communicate_are_read), fastfix/allow/0.4.3-frr-importchk.yml flip #20 (tests.test_frr_config_load::test_the_error_names_every_node_and_every_line_exactly), fastfix/allow/0.4.3-frr-importchk.yml flip #21 (tests.test_frr_config_load::test_the_reason_keeps_the_last_200_characters), fastfix/allow/0.4.3-frr-importchk.yml flip #24 (tests.test_mgmt::test_run_refuses_a_routing_node_whose_route_isnt_handled), fastfix/allow/0.4.3-frr-importchk.yml flip #35 (tests.test_runner_mutants::test_run_reads_the_sr_linux_load_on_a_lab_it_deployed), fastfix/allow/0.4.3-rest.yml flip #2 (tests.oracles.FP-042-UNNSESS.test_oracle_fp_042_unnsess::test_every_unnumbered_neighbor_is_recorded_or_a_named_gap), fastfix/allow/0.4.3-srl-evpn.yml flip #1 (tests.test_redteam::test_accepted_limits_are_published_and_still_behave_as_documented[RT-0058-srl-evpn-bgp-route-absent]), fastfix/allow/0.4.3-srl-evpn.yml flip #2 (tests.test_verdict_drivers::test_srl_bgp_paths_commands), fastfix/allow/0.4.3-srl-evpn.yml flip #3 (tests.test_verdict_drivers::test_srl_evidence_is_kept_everywhere), fastfix/allow/0.4.3-srl-evpn.yml flip #4 (tests.test_verdict_drivers::test_srl_local_pref_from_the_neighbor), fastfix/allow/0.4.3-srl-evpn.yml flip #5 (tests.test_verdict_drivers::test_srl_routes), fastfix/allow/0.4.3-srl-evpn.yml flip #6 (tests.test_driver_false_pass::test_srl_existing_network_instance_without_the_route_is_a_real_absence), fastfix/allow/0.4.3-srl-evpn.yml flip #7 (tests.test_driver_false_pass::test_srl_unknown_network_instance_raises_instead_of_no_routes), fastfix/allow/0.4.3-unnsess-newread.yml flip #1 (tests.oracles.FP-042-UNNSESS.test_oracle_fp_042_unnsess::test_a_169_254_link_is_numbered_and_guarded), fastfix/allow/0.4.3-unnsess-newread.yml flip #2 (tests.oracles.FP-042-UNNSESS.test_oracle_fp_042_unnsess::test_a_point_to_point_address_is_its_subnet_or_a_gap), fastfix/allow/0.4.3-unnsess-newread.yml flip #3 (tests.oracles.FP-042-FRR102.test_oracle_fp_042_frr102::test_record_writes_both_prefixes_without_a_gap), fastfix/allow/0.4.3-unnsess-newread.yml flip #4 (tests.oracles.FP-042-UNNUMBERED.test_oracle_fp_042_unnumbered::test_unnumbered_fabric_link_is_named_not_a_gap), fastfix/allow/0.4.3-unnsess-newread.yml flip #5 (tests.test_oracle_guards_fp_042_unnsess::test_an_ordinary_address_still_reads_as_its_subnet), fastfix/allow/0.4.3-unnsess-newread.yml flip #6 (tests.test_oracle_guards_fp_042_unnsess::test_the_numbered_lan_keeps_its_guard), fastfix/allow/0.4.3-unnsess-newread.yml flip #7 (tests.test_oracle_guards_fp_042_unnsess::test_the_unnumbered_link_is_still_named_and_unguarded); the published judge never validated these 47 allowlist entries, only the bootstrap (HEAD) judge did, which is code the candidate can change: review each by hand before accepting (fastfix/allow/0.4.3-eos-agg.yml flip #1: tests.test_driver_false_pass::test_eos_vrf_missing_from_answer_raises FAIL -> PASS; fastfix/allow/0.4.3-eos-agg.yml flip #2: tests.test_verdict_drivers::test_eos_routes_rules FAIL -> PASS; fastfix/allow/0.4.3-eos-agg.yml flip #3: tests.test_redteam::test_driver_case_does_not_pass[RT-0016-eos-leak-received-not-selected] FAIL -> PASS; fastfix/allow/0.4.3-eos-agg.yml flip #4: tests.test_redteam::test_driver_case_does_not_pass[RT-0025-eos-ospf6-never-matches] FAIL -> PASS; fastfix/allow/0.4.3-eos-agg.yml flip #5: tests.test_redteam::test_driver_case_does_not_pass[RT-0037-eos-unmapped-route-type-passes-present-false] FAIL -> PASS; fastfix/allow/0.4.3-eos-agg.yml flip #8: tests.test_verdict_drivers::test_eos_route_types[aggregate-aggregate] FAIL -> PASS; fastfix/allow/0.4.3-eos-nonbgp.yml flip #1: tests.test_driver_false_pass::test_eos_existing_vrf_without_the_route_is_a_real_absence FAIL -> PASS; fastfix/allow/0.4.3-eos-nonbgp.yml flip #2: tests.test_verdict_drivers::test_default_vrf_everywhere FAIL -> PASS; fastfix/allow/0.4.3-eos-nonbgp.yml flip #3: tests.test_verdict_drivers::test_eos_routes_commands FAIL -> PASS; fastfix/allow/0.4.3-eos-nonbgp.yml flip #4: tests.test_redteam::test_accepted_limits_are_published_and_still_behave_as_documented[RT-0056-eos-floating-static-not-selected] FAIL -> PASS; fastfix/allow/0.4.3-eos-nonbgp.yml flip #5: tests.test_redteam::test_accepted_limits_are_published_and_still_behave_as_documented[RT-0063-eos-ospf-default-behind-static] FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #3: tests.test_frr_config_load::test_a_bridge_a_ceos_node_or_an_unreadable_host_before_an_frr_node_never_ends_the_scan FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #4: tests.test_frr_config_load::test_a_bridge_has_no_boot_log_to_read FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #5: tests.test_frr_config_load::test_a_clean_boot_still_passes FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #6: tests.test_frr_config_load::test_a_driver_set_in_the_file_decides_that_a_node_is_frr FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #7: tests.test_frr_config_load::test_a_node_whose_driver_is_unknown_is_read_too FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #8: tests.test_frr_config_load::test_a_plain_host_with_an_unknown_driver_is_not_an_error FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #9: tests.test_frr_config_load::test_a_rejected_line_on_any_frr_node_makes_the_run_an_error[False] FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #10: tests.test_frr_config_load::test_a_rejected_line_on_any_frr_node_makes_the_run_an_error[True] FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #11: tests.test_frr_config_load::test_an_applied_line_passes_the_run FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #12: tests.test_frr_config_load::test_an_frr_log_with_no_sign_of_a_config_load_is_an_error FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #13: tests.test_frr_config_load::test_an_unreadable_boot_log_is_an_error FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #14: tests.test_frr_config_load::test_an_unreadable_running_config_or_file_keeps_the_error_and_says_why[conf] FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #15: tests.test_frr_config_load::test_an_unreadable_running_config_or_file_keeps_the_error_and_says_why[running] FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #16: tests.test_frr_config_load::test_an_unreadable_running_config_without_a_reason_says_so FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #17: tests.test_frr_config_load::test_no_running_config_is_read_without_a_failure_to_communicate FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #18: tests.test_frr_config_load::test_only_frr_nodes_are_read FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #19: tests.test_frr_config_load::test_only_the_daemons_that_answered_failure_to_communicate_are_read FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #20: tests.test_frr_config_load::test_the_error_names_every_node_and_every_line_exactly FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #21: tests.test_frr_config_load::test_the_reason_keeps_the_last_200_characters FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #24: tests.test_mgmt::test_run_refuses_a_routing_node_whose_route_isnt_handled FAIL -> PASS; fastfix/allow/0.4.3-frr-importchk.yml flip #35: tests.test_runner_mutants::test_run_reads_the_sr_linux_load_on_a_lab_it_deployed FAIL -> PASS; fastfix/allow/0.4.3-rest.yml flip #2: tests.oracles.FP-042-UNNSESS.test_oracle_fp_042_unnsess::test_every_unnumbered_neighbor_is_recorded_or_a_named_gap FAIL -> PASS; fastfix/allow/0.4.3-srl-evpn.yml flip #1: tests.test_redteam::test_accepted_limits_are_published_and_still_behave_as_documented[RT-0058-srl-evpn-bgp-route-absent] FAIL -> PASS; fastfix/allow/0.4.3-srl-evpn.yml flip #2: tests.test_verdict_drivers::test_srl_bgp_paths_commands FAIL -> PASS; fastfix/allow/0.4.3-srl-evpn.yml flip #3: tests.test_verdict_drivers::test_srl_evidence_is_kept_everywhere FAIL -> PASS; fastfix/allow/0.4.3-srl-evpn.yml flip #4: tests.test_verdict_drivers::test_srl_local_pref_from_the_neighbor FAIL -> PASS; fastfix/allow/0.4.3-srl-evpn.yml flip #5: tests.test_verdict_drivers::test_srl_routes FAIL -> PASS; fastfix/allow/0.4.3-srl-evpn.yml flip #6: tests.test_driver_false_pass::test_srl_existing_network_instance_without_the_route_is_a_real_absence FAIL -> PASS; fastfix/allow/0.4.3-srl-evpn.yml flip #7: tests.test_driver_false_pass::test_srl_unknown_network_instance_raises_instead_of_no_routes FAIL -> PASS; fastfix/allow/0.4.3-unnsess-newread.yml flip #1: tests.oracles.FP-042-UNNSESS.test_oracle_fp_042_unnsess::test_a_169_254_link_is_numbered_and_guarded FAIL -> PASS; fastfix/allow/0.4.3-unnsess-newread.yml flip #2: tests.oracles.FP-042-UNNSESS.test_oracle_fp_042_unnsess::test_a_point_to_point_address_is_its_subnet_or_a_gap FAIL -> PASS; fastfix/allow/0.4.3-unnsess-newread.yml flip #3: tests.oracles.FP-042-FRR102.test_oracle_fp_042_frr102::test_record_writes_both_prefixes_without_a_gap FAIL -> PASS; fastfix/allow/0.4.3-unnsess-newread.yml flip #4: tests.oracles.FP-042-UNNUMBERED.test_oracle_fp_042_unnumbered::test_unnumbered_fabric_link_is_named_not_a_gap FAIL -> PASS; fastfix/allow/0.4.3-unnsess-newread.yml flip #5: tests.test_oracle_guards_fp_042_unnsess::test_an_ordinary_address_still_reads_as_its_subnet FAIL -> PASS; fastfix/allow/0.4.3-unnsess-newread.yml flip #6: tests.test_oracle_guards_fp_042_unnsess::test_the_numbered_lan_keeps_its_guard FAIL -> PASS; fastfix/allow/0.4.3-unnsess-newread.yml flip #7: tests.test_oracle_guards_fp_042_unnsess::test_the_unnumbered_link_is_still_named_and_unguarded FAIL -> PASS): accept in accepted.json [fingerprint 21eb75032a397820] (accepted: Judged by the v0.4.2 judge against the published base. The only lines left are the one the historic record fastfix/historic/0.4.3.json waives (commit efae4fdafc, reviewed and owner-approved) and the lines the gate-naming and kind bridges drop for 0.4.3 against v0.4.2 (each named in the run). No unexplained FAIL/UNKNOWN -> PASS flip. Accepted by the owner on 2026-11-23. Fingerprint updated on b9ae577: the only change is the release_gate.py blob named in a gate-naming bridge line (715a7319217a), reviewed by adv-reprobridge.) |
| every src/ commit names an independent oracle that failed before it, or says why not (fastfix_gate.py reproduce) | MAJOR | **ACCEPTED** | 52.3 s | blocked only by 3 line(s) the historic record fastfix/historic/0.4.3.json waives (commits 0306e3ca8f) and 2 line(s) the oracle-harness bridge drops for cc4744217d Fixes-Oracle: FP-043-MGMTNH; the published judge's own check_fix, rerun with the oracle as 77bc480b7e wrote it, found nothing: cc4744217d Fixes-Oracle: FP-043-MGMTNH: fails on fe65627a6b, checked against the fix (oracle as of 77bc480b7e, harness from the base): accept in accepted.json [fingerprint ea7748fb5e96759b] (accepted: Blocked only by the three lines the historic record fastfix/historic/0.4.3.json waives for 0306e3ca8f (reviewed and owner-approved) and the two lines the oracle-harness bridge drops for cc4744217d (FP-043-MGMTNH): the gate reran v0.4.2's own check_fix with the oracle as 77bc480 has it, and every test failed on the parent with the bug's assertion and passed on the fix (releases/0.4.3/repro-bridge-proof.txt). Bridge reviewed by adv-reprobridge. Accepted by the owner on 2026-11-23, conditional on that review, which approved.) |
| no unexplained FAIL/UNKNOWN -> PASS against the published release (fastfix_gate.py loosening) | MAJOR | **ACCEPTED** | 1.8 min | blocked only by 1 line(s) the historic record fastfix/historic/0.4.3.json waives (commits efae4fdafc): accept in accepted.json [fingerprint b5eea9ac3f642ef3] (accepted: Blocked only by the one line the historic record waives (commit efae4fdafc, reviewed and owner-approved). Accepted by the owner on 2026-11-23.) |
| every must-not-pass fixture ran at the published release on this host | MAJOR | **ACCEPTED** | 0.0 s | 65 not compared (skipped at the published release, 61cd95de8b) (65 of them skipped the same way at the candidate) [fingerprint fcc3fa2f7ec1434b] (accepted: 65 must-not-pass fixtures skip at v0.4.2 on this host and skip the same way at the candidate, so they compare nothing in either direction; they run in the live layer's labs. Accepted by the owner on 2026-11-23.) |
| every oracle's plant still applies and its oracle still catches it (fastfix_gate.py plants) | BLOCKER | **PASS** | 43.3 s | 24 of 24 plants caught (24 applied); plant: none 13 (owed ports); no fix yet 0, by BOOTSTRAP: this commit's own fastfix_gate.py (v0.4.2 predates the command; allowed only for 0.4.3) |
| no oracle without a fix has waited since the published release (fastfix_gate.py plants) | MAJOR | **PASS** | 0.0 s | none |
| the published release's own fastfix_gate.py judged dominance and plants | MAJOR | **ACCEPTED** | 0.0 s | BOOTSTRAP: dominance and plants judged by this commit's own fastfix_gate.py, because v0.4.2 predates the commands; accept this once, for 0.4.3 only [fingerprint 5c40e51422e0d657] (accepted: BOOTSTRAP, once: v0.4.2 predates the dominance and plants commands, so this commit's own fastfix_gate.py judged them. Allowed for 0.4.3 only; 0.4.4 is judged by the v0.4.3 copy. Accepted by the owner on 2026-11-23.) |
| a historic record waives only exact lines about its own commits, each one used | BLOCKER | **PASS** | 0.0 s | fastfix/historic/0.4.3.json: 4 line(s) waived, each one used |
| CHANGELOG has no Unreleased entries left (all under 0.4.3) | BLOCKER | **PASS** | 0.0 s | cut |
| corpus v1: the committed results ran on this verdict code (G3) | BLOCKER | **PASS** | 0.0 s | fresh |
| corpus v2: the committed results ran on this verdict code (G3) | BLOCKER | **PASS** | 0.0 s | fresh |
| tag v0.4.3 does not exist yet, here or at origin | BLOCKER | **PASS** | 0.0 s | unused |
| PyPI has no netdryrun 0.4.3 yet | BLOCKER | **PASS** | 0.0 s | HTTP 404 |

<details><summary>ACCEPTED: no unexplained FAIL/UNKNOWN -> PASS against the base (fastfix_gate.py loosening)</summary>

`/home/ndr/.venvs/netdryrun/bin/python /tmp/ndr-fastfix-gate-91rqhonr/fastfix_gate.py loosening --repo /home/ndr/gate043su-5131718 --base 61cd95de8b5446d6adf24deda43f9bfb6957ee20`

```text
waived: BLOCKED efae4fdafc has no Session: trailer, so the allowlist's independence can't be shown
dropped by the gate-naming bridge: BLOCKED loosening flip with no reviewed allowlist entry: gate :: scripts/fastfix_gate.py: FAIL -> PASS
dropped by the gate-naming bridge: BLOCKED loosening flip with no reviewed allowlist entry: gate :: scripts/release_gate.py: FAIL -> PASS
dropped by the gate-naming bridge: BLOCKED loosening flip with no reviewed allowlist entry: gate :: scripts/surfaces_agree.py: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.oracles.FP-042-UNNSESS.test_oracle_fp_042_unnsess::test_every_unnumbered_neighbor_is_recorded_or_a_named_gap: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_driver_false_pass::test_eos_existing_vrf_without_the_route_is_a_real_absence: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_a_bridge_a_ceos_node_or_an_unreadable_host_before_an_frr_node_never_ends_the_scan: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_a_bridge_has_no_boot_log_to_read: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_a_clean_boot_still_passes: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_a_driver_set_in_the_file_decides_that_a_node_is_frr: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_a_node_whose_driver_is_unknown_is_read_too: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_a_plain_host_with_an_unknown_driver_is_not_an_error: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_a_rejected_line_on_any_frr_node_makes_the_run_an_error[False]: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_a_rejected_line_on_any_frr_node_makes_the_run_an_error[True]: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_an_applied_line_passes_the_run: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_an_frr_log_with_no_sign_of_a_config_load_is_an_error: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_an_unreadable_boot_log_is_an_error: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_an_unreadable_running_config_or_file_keeps_the_error_and_says_why[conf]: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_an_unreadable_running_config_or_file_keeps_the_error_and_says_why[running]: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_an_unreadable_running_config_without_a_reason_says_so: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_no_running_config_is_read_without_a_failure_to_communicate: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_only_frr_nodes_are_read: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_only_the_daemons_that_answered_failure_to_communicate_are_read: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_the_error_names_every_node_and_every_line_exactly: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_frr_config_load::test_the_reason_keeps_the_last_200_characters: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_mgmt::test_run_refuses_a_routing_node_whose_route_isnt_handled: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_redteam::test_accepted_limits_are_published_and_still_behave_as_documented[RT-0056-eos-floating-static-not-selected]: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_redteam::test_accepted_limits_are_published_and_still_behave_as_documented[RT-0058-srl-evpn-bgp-route-absent]: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_redteam::test_accepted_limits_are_published_and_still_behave_as_documented[RT-0063-eos-ospf-default-behind-static]: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_runner_mutants::test_run_reads_the_sr_linux_load_on_a_lab_it_deployed: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_default_vrf_everywhere: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_eos_route_types[aggregate-aggregate]: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_eos_routes_commands: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_eos_routes_rules: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_srl_bgp_paths_commands: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_srl_evidence_is_kept_everywhere: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_srl_local_pref_from_the_neighbor: FAIL -> PASS
dropped by the kind bridge: BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_srl_routes: FAIL -> PASS
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #1: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #2: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #3: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #4: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #5: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #8: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-eos-nonbgp.yml flip #1: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-eos-nonbgp.yml flip #2: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-eos-nonbgp.yml flip #3: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-eos-nonbgp.yml flip #4: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-eos-nonbgp.yml flip #5: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #3: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #4: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #5: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #6: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #7: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #8: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #9: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #10: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #11: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #12: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #13: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #14: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #15: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #16: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #17: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #18: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #19: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #20: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #21: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #24: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #35: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the gate-naming bridge: BLOCKED fastfix/allow/0.4.3-gate.yml: allows gate :: scripts/fastfix_gate.py@a035930cfb1f FAIL -> PASS, which is not a flip in this change (stale or pre-loaded entries block)
dropped by the gate-naming bridge: BLOCKED fastfix/allow/0.4.3-gate.yml: allows gate :: scripts/release_gate.py@715a7319217a FAIL -> PASS, which is not a flip in this change (stale or pre-loaded entries block)
dropped by the gate-naming bridge: BLOCKED fastfix/allow/0.4.3-gate.yml: allows gate :: scripts/fastfix_cmdlog.py@f8d93ecbe443 FAIL -> PASS, which is not a flip in this change (stale or pre-loaded entries block)
dropped by the gate-naming bridge: BLOCKED fastfix/allow/0.4.3-gate.yml: allows gate :: tests/fakes.py@9daf357ee940 FAIL -> PASS, which is not a flip in this change (stale or pre-loaded entries block)
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-rest.yml flip #2: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the gate-naming bridge: BLOCKED fastfix/allow/0.4.3-rest.yml: allows gate :: scripts/surfaces_agree.py@15990540b1e6 FAIL -> PASS, which is not a flip in this change (stale or pre-loaded entries block)
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #1: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #2: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #3: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #4: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #5: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #6: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #7: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #1: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #2: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #3: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #4: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #5: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #6: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
dropped by the kind bridge: BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #7: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']

[... 117 earlier lines]
BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_eos_routes_rules: FAIL -> PASS
BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_srl_bgp_paths_commands: FAIL -> PASS
BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_srl_evidence_is_kept_everywhere: FAIL -> PASS
BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_srl_local_pref_from_the_neighbor: FAIL -> PASS
BLOCKED loosening flip with no reviewed allowlist entry: fixtures :: tests.test_verdict_drivers::test_srl_routes: FAIL -> PASS
  (fixtures: the base's guard test no longer holds on the candidate's code. It counts as PASS because the gate can't tell a pass from a changed status such as failed -> error; read the test's failure, and if the tool still refuses, allow it citing the updated test as evidence)
BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #1: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #2: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #3: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #4: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #5: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-eos-agg.yml flip #8: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-eos-nonbgp.yml flip #1: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-eos-nonbgp.yml flip #2: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-eos-nonbgp.yml flip #3: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-eos-nonbgp.yml flip #4: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-eos-nonbgp.yml flip #5: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #3: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #4: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #5: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #6: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #7: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #8: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #9: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #10: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #11: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #12: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #13: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #14: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #15: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #16: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #17: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #18: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #19: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #20: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #21: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #24: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-frr-importchk.yml flip #35: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-gate.yml: allows gate :: scripts/fastfix_gate.py@a035930cfb1f FAIL -> PASS, which is not a flip in this change (stale or pre-loaded entries block)
BLOCKED fastfix/allow/0.4.3-gate.yml: allows gate :: scripts/release_gate.py@715a7319217a FAIL -> PASS, which is not a flip in this change (stale or pre-loaded entries block)
BLOCKED fastfix/allow/0.4.3-gate.yml: allows gate :: scripts/fastfix_cmdlog.py@f8d93ecbe443 FAIL -> PASS, which is not a flip in this change (stale or pre-loaded entries block)
BLOCKED fastfix/allow/0.4.3-gate.yml: allows gate :: tests/fakes.py@9daf357ee940 FAIL -> PASS, which is not a flip in this change (stale or pre-loaded entries block)
BLOCKED fastfix/allow/0.4.3-rest.yml flip #2: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-rest.yml: allows gate :: scripts/surfaces_agree.py@15990540b1e6 FAIL -> PASS, which is not a flip in this change (stale or pre-loaded entries block)
BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #1: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #2: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #3: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #4: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #5: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #6: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-srl-evpn.yml flip #7: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #1: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #2: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #3: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #4: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #5: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #6: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED fastfix/allow/0.4.3-unnsess-newread.yml flip #7: keys must be exactly ['case', 'evidence', 'from', 'reviewed_by', 'source', 'to', 'why']
BLOCKED efae4fdafc has no Session: trailer, so the allowlist's independence can't be shown
loosening: BLOCKED (37 unexplained flip(s), 53 problem(s))
```

</details>

<details><summary>ACCEPTED: every src/ commit names an independent oracle that failed before it, or says why not (fastfix_gate.py reproduce)</summary>

`/home/ndr/.venvs/netdryrun/bin/python /tmp/ndr-fastfix-gate-91rqhonr/fastfix_gate.py reproduce --repo /home/ndr/gate043su-5131718 --range 61cd95de8b5446d6adf24deda43f9bfb6957ee20..HEAD`

```text
waived: BLOCKED 0306e3ca8f: Fixes-Oracle: 'unnsess-adversary MINOR-1,2,3,6' is not a bug ID like RT-0036
waived: BLOCKED 0306e3ca8f changes shipped code (src/, action.yml, templates/) without 'Fixes-Oracle: <ID>' or 'No-Oracle: <reason, 20+ characters>'
waived: BLOCKED 0306e3ca8f changes tests/oracles/ but is a fix or a merge: oracles change only in oracle commits
dropped by the oracle-harness bridge: BLOCKED cc4744217d Fixes-Oracle: FP-043-MGMTNH: every oracle test must fail on the parent fe65627a6b with an assertion (pytest exit 2; not an assertion failure: ::tests.oracles.FP-043-MGMTNH.test_oracle_fp_043_mgmtnh)
dropped by the oracle-harness bridge: BLOCKED cc4744217d Fixes-Oracle: FP-043-MGMTNH: the oracle must pass on the fix (pytest exit 2, 0 failed, 1 errors, 0 skipped)

  12574f4cf5 Fixes-Oracle: FP-043-UNNSESSCHK: fails on b10448ac29, checked against the fix (oracle as of b10448ac29, harness from the base)
  02a0060ed7 Fixes-Oracle: FP-043-SRLEVPNVRF: fails on d8fee26b71, checked against the fix (oracle as of d8fee26b71, harness from the base)
  c260a0c508 Fixes-Oracle: FP-043-FRRIMPORTCHK: fails on 4a9fca8cb4, checked against the fix (oracle as of 4a9fca8cb4, harness from the base)
  bf3d4cde22 Fixes-Oracle: FP-043-EOSNONBGP: fails on 8a129acf71, checked against the fix (oracle as of 8a129acf71, harness from the base)
  26589474b8 Fixes-Oracle: FP-043-EOSAGG: fails on 27fefefbf0, checked against the fix (oracle as of 937dfb1b7a, harness from the base)
  cc4744217d Fixes-Oracle: FP-043-MGMTNH: fails on fe65627a6b, checked against the fix (oracle as of a8e6929dd6, harness from the base)
  770a188d3d Fixes-Oracle: FP-043-FRRIC1021: fails on 8967ffaf9e, checked against the fix (oracle as of 8967ffaf9e, harness from the base)
  188 commits, 7 fix commits, 37 oracles held at the candidate
BLOCKED 0306e3ca8f: Fixes-Oracle: 'unnsess-adversary MINOR-1,2,3,6' is not a bug ID like RT-0036
BLOCKED 0306e3ca8f changes shipped code (src/, action.yml, templates/) without 'Fixes-Oracle: <ID>' or 'No-Oracle: <reason, 20+ characters>'
BLOCKED 0306e3ca8f changes tests/oracles/ but is a fix or a merge: oracles change only in oracle commits
BLOCKED cc4744217d Fixes-Oracle: FP-043-MGMTNH: every oracle test must fail on the parent fe65627a6b with an assertion (pytest exit 2; not an assertion failure: ::tests.oracles.FP-043-MGMTNH.test_oracle_fp_043_mgmtnh)
BLOCKED cc4744217d Fixes-Oracle: FP-043-MGMTNH: the oracle must pass on the fix (pytest exit 2, 0 failed, 1 errors, 0 skipped)
reproduce: BLOCKED (0 unexplained flip(s), 5 problem(s))
```

</details>

<details><summary>ACCEPTED: no unexplained FAIL/UNKNOWN -> PASS against the published release (fastfix_gate.py loosening)</summary>

`/home/ndr/.venvs/netdryrun/bin/python /tmp/ndr-published-judge-zdduyxsk/dominance_judge.py loosening --repo /home/ndr/gate043su-5131718 --base 61cd95de8b5446d6adf24deda43f9bfb6957ee20 --candidate 51317187529b7bed72652238e5fdd8b9f0618036 --dominance --json /home/ndr/gate043su-5131718/releases/0.4.3/gate/dominance.json`

```text
waived: BLOCKED efae4fdafc has no Session: trailer, so the allowlist's independence can't be shown

[... 126 earlier lines]
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_gate_uses_positive_results_to_skip_dead_nodes: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_gate_warning_when_a_node_never_answers: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_good_settle_and_hold[0.0]: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_good_settle_and_hold[0]: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_good_settle_and_hold[1000000000.0]: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_hold_is_passed_to_the_post_convergence_checks: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_inject_routes_needs_an_frr_node: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_interrupted_by_sigterm: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_keep_leaves_the_lab_and_never_registers_it: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_keep_on_failure[False-0]: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_keep_on_failure[True-1]: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_keep_on_failure_does_not_apply_to_an_interrupted_run: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_later_scenarios_are_skipped_when_the_network_does_not_recover: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_negative_checks_run_after_convergence_and_hold: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_no_deploy_means_no_setup_and_no_destroy: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_no_signal_during_cleanup_after_an_interrupt: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_node_that_never_reports_bgp_neighbors_is_released_at_the_cap_with_a_warning: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_node_without_bgp_neighbors_yet_is_not_converged: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_not_converged_checks_are_reported_once_and_not_held: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_only_passing_positive_checks_must_recover: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_positive_check_passes_on_two_samples_and_is_not_held: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_post_convergence_check_is_not_judged_on_two_early_samples: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_recovered_network_adds_nothing: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_report_started: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_results_of_every_phase_are_kept: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_run_defaults_settle_and_hold_10s: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_run_scenario_gate_ignores_sessions_a_top_level_check_expects_down: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_scenario_drivers_built_mid_scenario_get_their_override: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_scenario_recovery_is_checked: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_scenario_results_are_reported: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_scenarios_on_nodes_that_gave_state_still_run_after_an_unready_main_phase: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_settle_waits_at_least_30s_when_nothing_proved_convergence: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_short_advertisement_intervals_leave_the_windows_alone: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_signal_during_cleanup_is_raised_after_it: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_the_console_never_streams_a_pass_that_turns_inconclusive: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_the_no_neighbors_result_is_a_complete_failed_result: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_the_report_names_each_nodes_image_digest_and_nos_version: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-frr-importchk.yml: fixtures :: tests.test_verdict_runner::test_unreadable_snapshot_after_a_readable_failure_is_still_an_error: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-gate.yml: gate :: scripts/fastfix_gate.py@a035930cfb1f: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-gate.yml: gate :: scripts/release_gate.py@715a7319217a: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-gate.yml: gate :: scripts/fastfix_cmdlog.py@f8d93ecbe443: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-gate.yml: gate :: tests/fakes.py@9daf357ee940: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-rest.yml: gate :: scripts/surfaces_agree.py@15990540b1e6: FAIL -> PASS
  allowed by fastfix/allow/0.4.3-rest.yml: fixtures :: tests.oracles.FP-042-UNNSESS.test_oracle_fp_042_unnsess::test_every_unnumbered_neighbor_is_recorded_or_a_named_gap: FAIL -> PASS [new-read on *]
  allowed by fastfix/allow/0.4.3-srl-evpn.yml: fixtures :: tests.test_redteam::test_accepted_limits_are_published_and_still_behave_as_documented[RT-0058-srl-evpn-bgp-route-absent]: FAIL -> PASS [new-read on srlinux]
  allowed by fastfix/allow/0.4.3-srl-evpn.yml: fixtures :: tests.test_verdict_drivers::test_srl_bgp_paths_commands: FAIL -> PASS [new-read on srlinux]
  allowed by fastfix/allow/0.4.3-srl-evpn.yml: fixtures :: tests.test_verdict_drivers::test_srl_evidence_is_kept_everywhere: FAIL -> PASS [new-read on srlinux]
  allowed by fastfix/allow/0.4.3-srl-evpn.yml: fixtures :: tests.test_verdict_drivers::test_srl_local_pref_from_the_neighbor: FAIL -> PASS [new-read on srlinux]
  allowed by fastfix/allow/0.4.3-srl-evpn.yml: fixtures :: tests.test_verdict_drivers::test_srl_routes: FAIL -> PASS [new-read on srlinux]
  allowed by fastfix/allow/0.4.3-srl-evpn.yml: fixtures :: tests.test_driver_false_pass::test_srl_existing_network_instance_without_the_route_is_a_real_absence: FAIL -> PASS [new-read on srlinux]
  allowed by fastfix/allow/0.4.3-srl-evpn.yml: fixtures :: tests.test_driver_false_pass::test_srl_unknown_network_instance_raises_instead_of_no_routes: FAIL -> PASS [new-read on srlinux]
  allowed by fastfix/allow/0.4.3-unnsess-newread.yml: fixtures :: tests.oracles.FP-042-UNNSESS.test_oracle_fp_042_unnsess::test_a_169_254_link_is_numbered_and_guarded: FAIL -> PASS [new-read on *]
  allowed by fastfix/allow/0.4.3-unnsess-newread.yml: fixtures :: tests.oracles.FP-042-UNNSESS.test_oracle_fp_042_unnsess::test_a_point_to_point_address_is_its_subnet_or_a_gap: FAIL -> PASS [new-read on *]
  allowed by fastfix/allow/0.4.3-unnsess-newread.yml: fixtures :: tests.oracles.FP-042-FRR102.test_oracle_fp_042_frr102::test_record_writes_both_prefixes_without_a_gap: FAIL -> PASS [new-read on *]
  allowed by fastfix/allow/0.4.3-unnsess-newread.yml: fixtures :: tests.oracles.FP-042-UNNUMBERED.test_oracle_fp_042_unnumbered::test_unnumbered_fabric_link_is_named_not_a_gap: FAIL -> PASS [new-read on *]
  allowed by fastfix/allow/0.4.3-unnsess-newread.yml: fixtures :: tests.test_oracle_guards_fp_042_unnsess::test_an_ordinary_address_still_reads_as_its_subnet: FAIL -> PASS [new-read on *]
  allowed by fastfix/allow/0.4.3-unnsess-newread.yml: fixtures :: tests.test_oracle_guards_fp_042_unnsess::test_the_numbered_lan_keeps_its_guard: FAIL -> PASS [new-read on *]
  allowed by fastfix/allow/0.4.3-unnsess-newread.yml: fixtures :: tests.test_oracle_guards_fp_042_unnsess::test_the_unnumbered_link_is_still_named_and_unguarded: FAIL -> PASS [new-read on *]
BLOCKED efae4fdafc has no Session: trailer, so the allowlist's independence can't be shown
loosening: BLOCKED (0 unexplained flip(s), 1 problem(s))
```

</details>

<details><summary>ACCEPTED: every must-not-pass fixture ran at the published release on this host</summary>

```text
tests.test_config_strict::test_every_docs_snippet_validates[README.md:150] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/add.md:16] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/ai-agents.md:233] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/batfish.md:21] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/github-action.md:104] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/github-action.md:125] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/github-action.md:13] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/github-action.md:146] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/github-action.md:71] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/github-action.md:89] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/guides/agent-pr.md:12] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/guides/first-pr.md:34] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/guides/frr-ci.md:180] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/guides/frr-ci.md:25] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/guides/sonic-ci.md:157] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/guides/sonic-ci.md:28] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/guides/your-lab.md:140] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/index.md:115] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1221] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:124] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1274] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1298] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1318] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1353] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1397] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1455] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1473] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1488] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1509] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1530] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:1819] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:2715] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:2775] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:2930] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:3013] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:3142] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:3195] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:322] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:3286] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:4109] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:4131] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:4152] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:4165] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:4177] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:4188] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:4200] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:4217] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:4307] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:5217] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/llms-full.txt:887] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/recipes.md:124] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/recipes.md:177] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/recipes.md:201] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/recipes.md:221] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/recipes.md:256] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/reference/junos.md:17] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/reference/verify.md:114] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/reference/verify.md:135] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/reference/verify.md:148] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/reference/verify.md:160] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/reference/verify.md:171] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/reference/verify.md:183] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/reference/verify.md:200] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/reference/verify.md:92] (known_false_passes): not a netdryrun.yml snippet
tests.test_config_strict::test_every_docs_snippet_validates[website/docs/tutorial.md:453] (known_false_passes): not a netdryrun.yml snippet
```

</details>

## Layer 2: unit tests on every supported Python

Commit `51317187529b7bed72652238e5fdd8b9f0618036` on `HEAD`; 2026-11-28 14:31:45 UTC; 53.5 min; Linux 6.18.58.1-microsoft-standard-WSL2 (x86_64); Python 3.10.12; --strict.

Tools: docker 29.9.2; uv 0.13.6 (x86_64-unknown-linux-gnu).

| Check | Severity | Result | Time | Notes |
|---|---|---|---|---|
| unit tests on Python 3.10.12 | BLOCKER | **PASS** | 8.2 min | 9779 passed, 66 skipped, 1 xfailed |
| unit tests on Python 3.11.18 | BLOCKER | **PASS** | 9.4 min | 9779 passed, 66 skipped, 1 xfailed |
| unit tests on Python 3.12.16 (with coverage) | BLOCKER | **PASS** | 11.4 min | 9779 passed, 66 skipped, 1 xfailed, 24 warnings |
| coverage of the verdict modules at or above the floors | MAJOR | **PASS** | 0.0 s | all at or above their floors |
| unit tests on Python 3.13.18 | BLOCKER | **PASS** | 9.7 min | 9779 passed, 66 skipped, 1 xfailed, 24 warnings |
| unit tests on Python 3.14.10 | BLOCKER | **PASS** | 10.4 min | 9779 passed, 66 skipped, 1 xfailed |
| unit tests in a plain python:3.12-slim container (no containerlab, no Docker) | BLOCKER | **PASS** | 4.3 min | 9577 passed, 268 skipped, 1 xfailed |

**Coverage of the verdict modules** (lines and branches, Python 3.12):

| Module | Lines | Branches | Covered | Floor |
|---|---|---|---|---|
| `src/netdryrun/checks.py` | 370/372 | 172/174 | 99.3% | 99% |
| `src/netdryrun/config.py` | 599/604 | 347/350 | 99.2% | 99% |
| `src/netdryrun/runner.py` | 1159/1166 | 560/566 | 99.2% | 98% |
| `src/netdryrun/drivers/` | 4048/4065 | 1737/1758 | 99.3% | 99% |
| `src/netdryrun/verify/engine.py` | 487/488 | 229/230 | 99.7% | 98% |
| `src/netdryrun/verify/intent.py` | 349/352 | 169/172 | 98.9% | 97% |
| `src/netdryrun/verify/frr.py` | 598/641 | 301/340 | 91.6% | 88% |
| `src/netdryrun/verify/snapshot.py` | 402/426 | 133/156 | 91.9% | 90% |
| `src/netdryrun/verify/converge.py` | 73/75 | 29/30 | 97.1% | 96% |
| `src/netdryrun/verify/run.py` | 527/562 | 182/212 | 91.6% | 83% |
| `src/netdryrun/verify/report.py` | 203/224 | 86/102 | 88.7% | 88% |
| `src/netdryrun/faults.py` | 276/283 | 108/112 | 97.2% | 96% |
| `src/netdryrun/mgmt.py` | 520/522 | 230/230 | 99.7% | 98% |

## Layer 4: mutation testing

Commit `51317187529b7bed72652238e5fdd8b9f0618036` on `HEAD`; 2026-11-28 14:27:02 UTC; 193.5 min; Linux 6.18.58.1-microsoft-standard-WSL2 (x86_64); Python 3.10.12.

Tools: mutmut python -m mutmut, version 3.8.0.

| Check | Severity | Result | Time | Notes |
|---|---|---|---|---|
| no surviving mutants in src/netdryrun/checks.py | BLOCKER | **PASS** | 187.6 min | 1582 generated, 1542/1582 caught (97.5%); not caught: 40 survived the tests, 0 in code no test runs, 40 accepted (32 equivalent, 8 message-text) |
| no surviving mutants in src/netdryrun/config.py | BLOCKER | **PASS** | 0.0 s | 1925 generated, 1822/1925 caught (94.6%); not caught: 103 survived the tests, 0 in code no test runs, 103 accepted (33 equivalent, 70 message-text) |
| no surviving mutants in src/netdryrun/runner.py | BLOCKER | **PASS** | 0.0 s | 3388 generated, 3238/3388 caught (95.6%); not caught: 150 survived the tests, 0 in code no test runs, 150 accepted (67 equivalent, 5 logging, 68 message-text, 5 safety, 5 timing-only) |
| no surviving mutants in src/netdryrun/drivers/ | BLOCKER | **PASS** | 0.0 s | 10131 generated, 9749/10131 caught (96.2%); not caught: 382 survived the tests, 0 in code no test runs, 382 accepted (175 equivalent, 205 message-text, 2 safety) |
| no surviving mutants in src/netdryrun/verify/engine.py | BLOCKER | **PASS** | 0.0 s | 1597 generated, 1534/1597 caught (96.1%); not caught: 63 survived the tests, 0 in code no test runs, 63 accepted (27 equivalent, 36 message-text) |
| no surviving mutants in src/netdryrun/verify/intent.py | BLOCKER | **PASS** | 0.0 s | 1146 generated, 1024/1146 caught (89.4%); not caught: 122 survived the tests, 0 in code no test runs, 122 accepted (13 equivalent, 109 message-text) |
| no surviving mutants in src/netdryrun/verify/frr.py | BLOCKER | **PASS** | 0.0 s | 2816 generated, 1990/2816 caught (70.7%); not caught: 826 survived the tests, 0 in code no test runs, 2 accepted (2 equivalent); 824 outside the gated functions (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item) |
| no surviving mutants in src/netdryrun/verify/snapshot.py | BLOCKER | **PASS** | 0.0 s | 1108 generated, 828/1108 caught (74.7%); not caught: 280 survived the tests, 0 in code no test runs; 280 outside the gated functions (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item) |
| no surviving mutants in src/netdryrun/verify/converge.py | BLOCKER | **PASS** | 0.0 s | 157 generated, 143/157 caught (91.1%); not caught: 14 survived the tests, 0 in code no test runs, 2 accepted (2 equivalent); 12 outside the gated functions (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item) |
| no surviving mutants in src/netdryrun/verify/run.py | BLOCKER | **PASS** | 0.0 s | 1473 generated, 1236/1473 caught (83.9%); not caught: 237 survived the tests, 0 in code no test runs, 7 accepted (7 equivalent); 230 outside the gated functions (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item) |
| no surviving mutants in src/netdryrun/verify/report.py | BLOCKER | **PASS** | 0.0 s | 842 generated, 543/842 caught (64.5%); not caught: 299 survived the tests, 0 in code no test runs; 299 outside the gated functions (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item) |
| no surviving mutants in src/netdryrun/faults.py | BLOCKER | **PASS** | 0.0 s | 831 generated, 743/831 caught (89.4%); not caught: 88 survived the tests, 0 in code no test runs, 13 accepted (13 equivalent); 75 outside the gated functions (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item) |
| no surviving mutants in src/netdryrun/mgmt.py | BLOCKER | **PASS** | 0.0 s | 1840 generated, 1812/1840 caught (98.5%); not caught: 28 survived the tests, 0 in code no test runs, 28 accepted (28 equivalent) |

**src/netdryrun/verify/frr.py: 824 survivors outside the gated functions** (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item): `verify.frr._nexthop` 142, `verify.frr.parse_attrs` 142, `verify.frr.parse_routes` 88, `verify.frr.parse_neighbors` 72, `verify.frr._parse_received` 58, `verify.frr.parse_bgp_table` 53, `verify.frr.parse_adj` 52, `verify.frr.show_command` 38, `verify.frr.parse_path` 33, `verify.frr._nexthops` 23, `verify.frr._dest_paths` 21, `verify.frr.FrrCollector._collect_items` 21, `verify.frr.FrrCollector._vtysh` 13, `verify.frr._check_total` 8, `verify.frr._obj` 8, `verify.frr._vrf` 8, `verify.frr._best_sent` 7, `verify.frr._str` 7, `verify.frr._communities` 6, `verify.frr._add_path_rx` 5, `verify.frr._int` 4, `verify.frr.FrrCollector._collect` 4, `verify.frr.sent_counters` 3, `verify.frr._opt_int` 2, `verify.frr.adv_intervals` 2, `verify.frr._bad` 1, `verify.frr._flag` 1, `verify.frr.add_path_tx` 1, `verify.frr.FrrCollector.__init__` 1

**src/netdryrun/verify/snapshot.py: 280 survivors outside the gated functions** (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item): `verify.snapshot.Snapshot.from_json` 41, `verify.snapshot.AsPath.build` 32, `verify.snapshot.decode` 31, `verify.snapshot.BgpAttrs.__post_init__` 27, `verify.snapshot.AsPath.parse` 22, `verify.snapshot.AsPath.__post_init__` 20, `verify.snapshot.AsPath.render` 20, `verify.snapshot.parse_asn` 13, `verify.snapshot.canon_ext_communities` 9, `verify.snapshot.canon_prefix` 9, `verify.snapshot.NextHop.__post_init__` 8, `verify.snapshot.canon_ip` 7, `verify.snapshot.BgpPath.__post_init__` 6, `verify.snapshot.ItemKey.where` 6, `verify.snapshot.canon_community` 5, `verify.snapshot.Session.__post_init__` 5, `verify.snapshot._typed` 4, `verify.snapshot.canon_large_community` 4, `verify.snapshot.RibEntry.__post_init__` 4, `verify.snapshot.canon_ext_community` 3, `verify.snapshot.Snapshot.to_json` 3, `verify.snapshot.PathNextHop.__post_init__` 1

**src/netdryrun/verify/converge.py: 12 survivors outside the gated functions** (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item): `verify.converge._moving` 12

**src/netdryrun/verify/run.py: 230 survivors outside the gated functions** (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item): `verify.run.verify` 57, `verify.run.materialize` 37, `verify.run.bind_sources` 24, `verify.run._git` 20, `verify.run.expand_bind` 16, `verify.run._hash_binds` 14, `verify.run._extract` 11, `verify.run.load_guards` 11, `verify.run._cat_files` 9, `verify.run._is_ref` 5, `verify.run.intent_edited` 5, `verify.run.real_side` 5, `verify.run._files` 4, `verify.run.resolve_bind` 4, `verify.run._hint` 3, `verify.run._now` 1, `verify.run._real` 1, `verify.run.confirm_by_rerun` 1, `verify.run.expects_bgp` 1, `verify.run.Side.locate` 1

**src/netdryrun/verify/report.py: 299 survivors outside the gated functions** (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item): `verify.report.markdown` 135, `verify.report.console` 91, `verify.report._summary` 25, `verify.report.item_json` 25, `verify.report._intent_json` 6, `verify.report._plain_yaml` 6, `verify.report.to_json` 6, `verify.report._diag` 5

**src/netdryrun/faults.py: 75 survivors outside the gated functions** (parsers that fail closed and rendering; their full zero is a 0.4.1 gate item): `faults.conflicts` 17, `faults.RouteInjection._apply_config` 13, `faults.parse_inject` 11, `faults.RouteInjection._vtysh` 11, `faults.RouteInjection.__init__` 10, `faults.RouteInjection._wait` 8, `faults.config_lines` 4, `faults.RouteInjection._as_path` 1

**Accepted entries that no longer survive** (4; remove them from accepted.json): `netdryrun.drivers.frr.x__bgp_json__mutmut_7`, `netdryrun.drivers.frr.x__bgp_json__mutmut_8`, `netdryrun.drivers.srlinux.x__json__mutmut_10`, `netdryrun.drivers.srlinux.x__json__mutmut_9`

**Surviving mutants by function** (2632 in all; every diff is in [mutants.md](mutants.md)):

| Function | Survivors |
|---|---|
| `verify.frr._nexthop` | 142 |
| `verify.frr.parse_attrs` | 142 |
| `verify.report.markdown` | 135 |
| `verify.report.console` | 91 |
| `verify.frr.parse_routes` | 88 |
| `verify.frr.parse_neighbors` | 72 |
| `verify.frr._parse_received` | 58 |
| `verify.run.verify` | 57 |
| `verify.frr.parse_bgp_table` | 53 |
| `verify.frr.parse_adj` | 52 |
| `verify.snapshot.Snapshot.from_json` | 41 |
| `verify.frr.show_command` | 38 |
| `verify.run.materialize` | 37 |
| `verify.frr.parse_path` | 33 |
| `verify.snapshot.AsPath.build` | 32 |
| `verify.snapshot.decode` | 31 |
| `config._validate_scenario` | 30 |
| `runner._bgp_convergence_gate` | 29 |
| `verify.intent._line` | 27 |
| `verify.snapshot.BgpAttrs.__post_init__` | 27 |
| `verify.intent._glob` | 25 |
| `verify.report._summary` | 25 |
| `verify.report.item_json` | 25 |
| `drivers.srlinux._received` | 24 |
| `verify.run.bind_sources` | 24 |
| `verify.frr._nexthops` | 23 |
| `runner._link_sessions` | 22 |
| `verify.snapshot.AsPath.parse` | 22 |
| `verify.frr.FrrCollector._collect_items` | 21 |
| `verify.frr._dest_paths` | 21 |
| `verify.intent._attr` | 21 |
| `checks._ping` | 20 |
| `verify.run._git` | 20 |
| `verify.snapshot.AsPath.__post_init__` | 20 |
| `verify.snapshot.AsPath.render` | 20 |
| `faults.conflicts` | 17 |
| `drivers.eos._summary` | 16 |
| `verify.run.expand_bind` | 16 |
| `runner._yaml_problem` | 15 |
| `verify.run._hash_binds` | 14 |
| `config._validate_check` | 13 |
| `faults.RouteInjection._apply_config` | 13 |
| `verify.frr.FrrCollector._vtysh` | 13 |
| `verify.snapshot.parse_asn` | 13 |
| `drivers.frr_import_check._settled` | 12 |
| `runner.run` | 12 |
| `verify.converge._moving` | 12 |
| `verify.intent.parse_intent` | 12 |
| `drivers.eos._as_path` | 11 |
| `faults.RouteInjection._vtysh` | 11 |
| `faults.parse_inject` | 11 |
| `verify.engine._session` | 11 |
| `verify.run._extract` | 11 |
| `verify.run.load_guards` | 11 |
| `config._validate_bgp_route` | 10 |
| `drivers.frr.gr_stale_window` | 10 |
| `faults.RouteInjection.__init__` | 10 |
| `runner.run_scenario` | 10 |
| `config.load` | 9 |
| `drivers.frr_import_check.read_node` | 9 |
| `drivers.nxos._as_path` | 9 |
| `drivers.srlinux.SrlDriver._read_path` | 9 |
| `runner._shape_problem` | 9 |
| `verify.intent._allow` | 9 |
| `verify.run._cat_files` | 9 |
| `verify.snapshot.canon_ext_communities` | 9 |
| `verify.snapshot.canon_prefix` | 9 |
| `config._describe` | 8 |
| `drivers.eos.EosDriver._add_path_ranges` | 8 |
| `drivers.eos._vrf` | 8 |
| `drivers.frr.count_neighbor_prefixes` | 8 |
| `drivers.frr.frr_eor` | 8 |
| `faults.RouteInjection._wait` | 8 |
| `runner._wait_fault_visible` | 8 |
| `runner.load_config` | 8 |
| `verify.engine._pins_ok` | 8 |
| `verify.engine.match` | 8 |
| `verify.frr._check_total` | 8 |
| `verify.frr._obj` | 8 |
| `verify.frr._vrf` | 8 |
| `verify.snapshot.NextHop.__post_init__` | 8 |
| `config._reject_unknown` | 7 |
| `drivers.nxos._bgp_prefix_rows` | 7 |
| `faults.RouteInjection.advertised` | 7 |
| `runner._NodeWatch.__call__` | 7 |
| `verify.engine._best_path` | 7 |
| `verify.frr._best_sent` | 7 |
| `verify.frr._str` | 7 |
| `verify.intent.check_nodes` | 7 |
| `verify.snapshot.canon_ip` | 7 |
| `drivers.base.load_json` | 6 |
| `drivers.frr._learned` | 6 |
| `drivers.frr.parse_paths_available` | 6 |
| `drivers.junos._as_path` | 6 |
| `drivers.srlinux._list` | 6 |
| `verify.engine._advertisement` | 6 |
| `verify.engine.baseline_problems` | 6 |
| `verify.frr._communities` | 6 |
| `verify.report._intent_json` | 6 |
| `verify.report._plain_yaml` | 6 |
| `verify.report.to_json` | 6 |
| `verify.snapshot.BgpPath.__post_init__` | 6 |
| `verify.snapshot.ItemKey.where` | 6 |
| `config.load_yaml` | 5 |
| `drivers.nxos._prefix_rows` | 5 |
| `drivers.srlinux.srl_eor` | 5 |
| `runner._link_end` | 5 |
| `runner._reach_then_hold` | 5 |
| `verify.frr._add_path_rx` | 5 |
| `verify.report._diag` | 5 |
| `verify.run._is_ref` | 5 |
| `verify.run.intent_edited` | 5 |
| `verify.run.real_side` | 5 |
| `verify.snapshot.Session.__post_init__` | 5 |
| `verify.snapshot.canon_community` | 5 |
| `checks._evaluate_all` | 4 |
| `config._StrictLoader._check_keys` | 4 |
| `drivers.base.Driver.bgp_received` | 4 |
| `drivers.eos._bgp_entries` | 4 |
| `drivers.eos._json` | 4 |
| `drivers.eos._table` | 4 |
| `drivers.frr.FrrDriver._confirm_vrf` | 4 |
| `drivers.frr.FrrDriver.bgp_neighbors` | 4 |
| `drivers.frr.FrrDriver.local_addresses` | 4 |
| `drivers.frr._withdrawn` | 4 |
| `drivers.frr.add_path_rx` | 4 |
| `drivers.frr.listed_stale` | 4 |
| `drivers.junos._next_hop` | 4 |
| `drivers.nxos._withdrawn` | 4 |
| `drivers.routeros.RouterosDriver._v4_prefix` | 4 |
| `drivers.srlinux._count_add_path_prefixes` | 4 |
| `drivers.srlinux._in_fib` | 4 |
| `drivers.srlinux._rib_rows` | 4 |
| `faults.config_lines` | 4 |
| `mgmt._eos_only_kernel_defaults` | 4 |
| `mgmt.parse_ip_route` | 4 |
| `runner._far_ends` | 4 |
| `verify.engine._flat` | 4 |
| `verify.engine.path_view` | 4 |
| `verify.frr.FrrCollector._collect` | 4 |
| `verify.frr._int` | 4 |
| `verify.intent.Allow.matches` | 4 |
| `verify.intent._attrs` | 4 |
| `verify.intent.parse_intent_text` | 4 |
| `verify.run._files` | 4 |
| `verify.run.resolve_bind` | 4 |
| `verify.snapshot.RibEntry.__post_init__` | 4 |
| `verify.snapshot._typed` | 4 |
| `verify.snapshot.canon_large_community` | 4 |
| `checks._bgp_prefixes` | 3 |
| `checks.run_round_robin` | 3 |
| `config.Fault.describe` | 3 |
| `config._suggest` | 3 |
| `config.normalize_as_path` | 3 |
| `drivers.base.Driver._exec` | 3 |
| `drivers.base.Driver.all_routes` | 3 |
| `drivers.base.unexpected` | 3 |
| `drivers.eos.parse_startup_config_errors` | 3 |
| `drivers.frr._bgp_json` | 3 |
| `drivers.junos._adv_interval` | 3 |
| `drivers.nxos.parse_startup_log` | 3 |
| `drivers.routeros.RouterosDriver.bgp_paths` | 3 |
| `drivers.srlinux.SrlDriver.bgp_paths` | 3 |
| `drivers.srlinux._json` | 3 |
| `drivers.srlinux._protocol` | 3 |
| `drivers.srlinux.srl_add_path_rx` | 3 |
| `mgmt.classify_eos` | 3 |
| `mgmt.prepare_linux` | 3 |
| `runner._routeros_peer` | 3 |
| `runner.preflight` | 3 |
| `verify.engine.config_lines_changed` | 3 |
| `verify.frr.sent_counters` | 3 |
| `verify.intent._prefix` | 3 |
| `verify.run._hint` | 3 |
| `verify.run.bind_reach` | 3 |
| `verify.snapshot.Snapshot.to_json` | 3 |
| `verify.snapshot.canon_ext_community` | 3 |
| `checks._describe_path` | 2 |
| `checks._reach_view` | 2 |
| `checks.inconclusive_reason` | 2 |
| `config._StrictLoader.construct_mapping` | 2 |
| `config.interface_peer` | 2 |
| `drivers.base.Driver.bgp_neighbors` | 2 |
| `drivers.base.Driver.bgp_paths` | 2 |
| `drivers.base.Driver.local_addresses` | 2 |
| `drivers.base.Driver.ping` | 2 |
| `drivers.base.Driver.routes` | 2 |
| `drivers.base.check_vrf_name` | 2 |
| `drivers.base.network` | 2 |
| `drivers.check_supported` | 2 |
| `drivers.eos.EosDriver._bgp_cli` | 2 |
| `drivers.eos.EosDriver.bgp_paths` | 2 |
| `drivers.eos._programmed` | 2 |
| `drivers.frr.FrrDriver.bgp_paths` | 2 |
| `drivers.frr.parse_config_load_errors` | 2 |
| `drivers.frr_import_check.guard` | 2 |
| `drivers.frr_import_check.parse_bgpd_config` | 2 |
| `drivers.frr_import_check.table_commands` | 2 |
| `drivers.junos.JunosDriver.bgp_paths` | 2 |
| `drivers.junos.JunosDriver.local_addresses` | 2 |
| `drivers.junos._afi` | 2 |
| `drivers.junos._destination` | 2 |
| `drivers.junos._filtered` | 2 |
| `drivers.junos._refuse_stale` | 2 |
| `drivers.junos._state` | 2 |
| `drivers.junos._strip_port` | 2 |
| `drivers.junos.parse_management_routes` | 2 |
| `drivers.nxos.NxosDriver.bgp_paths` | 2 |
| `drivers.nxos._communities` | 2 |
| `drivers.nxos._reply` | 2 |
| `drivers.nxos._rib_routes` | 2 |
| `drivers.nxos._rows` | 2 |
| `drivers.nxos.nxos_eor_text` | 2 |
| `drivers.srlinux.SrlDriver._evpn_choice` | 2 |
| `drivers.srlinux.SrlDriver.local_addresses` | 2 |
| `drivers.srlinux.parse_instance_state` | 2 |
| `faults.RouteInjection._is_injected` | 2 |
| `faults.RouteInjection.record_listed` | 2 |
| `mgmt._scan_eos` | 2 |
| `mgmt._settle_linux` | 2 |
| `runner._check_declared_peers` | 2 |
| `runner._sonic_config_bind` | 2 |
| `verify.converge.stable_snapshot` | 2 |
| `verify.engine.RouteView.best` | 2 |
| `verify.engine.attrs_view` | 2 |
| `verify.frr._opt_int` | 2 |
| `verify.frr.adv_intervals` | 2 |
| `verify.intent._ip` | 2 |
| `verify.intent.load_intent` | 2 |
| `verify.run.check_changed_binds` | 2 |
| `checks._bgp_route` | 1 |
| `checks._not_configured` | 1 |
| `checks._via` | 1 |
| `checks.converge_then_hold` | 1 |
| `config._is_network` | 1 |
| `config._only` | 1 |
| `config._validate_peers` | 1 |
| `config.parse_community` | 1 |
| `drivers.base.Driver.__init_subclass__` | 1 |
| `drivers.base.RepeatedKey.__init__` | 1 |
| `drivers.base.Route.__post_init__` | 1 |
| `drivers.base.as_int` | 1 |
| `drivers.base.must_bool` | 1 |
| `drivers.base.no_repeated_keys` | 1 |
| `drivers.eos.EosDriver.all_routes` | 1 |
| `drivers.eos._own_aggregate` | 1 |
| `drivers.frr.FrrDriver.all_routes` | 1 |
| `drivers.frr._bgp_paths_for_route_check` | 1 |
| `drivers.frr._bgp_paths_raw` | 1 |
| `drivers.frr_import_check._prefix` | 1 |
| `drivers.frr_import_check._startup_has_bgp` | 1 |
| `drivers.junos.JunosDriver._count_hidden` | 1 |
| `drivers.junos.JunosDriver.all_routes` | 1 |
| `drivers.junos.JunosDriver.management_routes` | 1 |
| `drivers.junos._protocol` | 1 |
| `drivers.junos._tables` | 1 |
| `drivers.nxos.NxosDriver.all_routes` | 1 |
| `drivers.nxos._bgp_paths_raw` | 1 |
| `drivers.nxos._body` | 1 |
| `drivers.nxos._flag` | 1 |
| `drivers.nxos._learned` | 1 |
| `drivers.nxos._peer` | 1 |
| `drivers.nxos._vrf_rows` | 1 |
| `drivers.nxos.parse_ping_reply` | 1 |
| `drivers.routeros.RouterosDriver.all_routes` | 1 |
| `drivers.routeros.RouterosDriver.nos_version` | 1 |
| `drivers.routeros_rest.classify_reply` | 1 |
| `drivers.routeros_state.best_paths` | 1 |
| `drivers.srlinux.SrlDriver._drop_looped` | 1 |
| `drivers.srlinux.SrlDriver._imported_paths` | 1 |
| `drivers.srlinux.SrlDriver.all_routes` | 1 |
| `drivers.srlinux._counted_if_up` | 1 |
| `drivers.stale.refuse_llgr_stale` | 1 |
| `faults.RouteInjection._as_path` | 1 |
| `faults.RouteInjection.established` | 1 |
| `faults.RouteInjection.sessions` | 1 |
| `mgmt._await_answer` | 1 |
| `mgmt._eos` | 1 |
| `mgmt._eos_key` | 1 |
| `mgmt._in_mgmt_subnet` | 1 |
| `mgmt._scan_linux` | 1 |
| `mgmt.check_eos` | 1 |
| `mgmt.check_linux` | 1 |
| `mgmt.check_node` | 1 |
| `mgmt.prepare` | 1 |
| `mgmt.prepare_eos` | 1 |
| `runner._NodeWatch.__init__` | 1 |
| `runner._container_iface` | 1 |
| `runner._names_iface` | 1 |
| `runner._routing_nodes` | 1 |
| `runner._sessions_over_links` | 1 |
| `runner._stretch_for_advertisement_intervals` | 1 |
| `verify.engine._propagated` | 1 |
| `verify.engine.changed_fields` | 1 |
| `verify.frr.FrrCollector.__init__` | 1 |
| `verify.frr._bad` | 1 |
| `verify.frr._flag` | 1 |
| `verify.frr.add_path_tx` | 1 |
| `verify.frr.configured_link_locals` | 1 |
| `verify.frr.parse_link_local` | 1 |
| `verify.intent._int_or_null` | 1 |
| `verify.intent._nodes` | 1 |
| `verify.run.Side.locate` | 1 |
| `verify.run._now` | 1 |
| `verify.run._real` | 1 |
| `verify.run.classify_nodes` | 1 |
| `verify.run.confirm_by_rerun` | 1 |
| `verify.run.expects_bgp` | 1 |
| `verify.run.unobserved_reasons` | 1 |
| `verify.snapshot.PathNextHop.__post_init__` | 1 |

## Layer 5: live matrix on the built package

Commit `51317187529b7bed72652238e5fdd8b9f0618036` on `HEAD`; 2026-11-28 17:41:54 UTC; 294.2 min; Linux 6.18.58.1-microsoft-standard-WSL2 (x86_64); Python 3.10.12; --strict.

Tools: containerlab ⣴⡾⠛⠛⠖ ⢠⣶⠟⠛⢷⣦ ⢸⣿⣧ ⣿ ⠘⠛⢻⡟⠛⠛ ⣾⣿⡀ ⣿⡇ ⣿⣿⡄ ⢸⡇ ⣿⡟⠛⠛⠃⢸⣿⠛⠛⣷⡄ [38;2;0;201;255m⣿⡇[0m ; docker 29.9.2.

| Check | Severity | Result | Time | Notes |
|---|---|---|---|---|
| build the wheel and the sdist | BLOCKER | **PASS** | 1.9 s | netdryrun-0.4.3-py3-none-any.whl |
| the wheel and the sdist carry NOTICE (Apache-2.0 section 4(d)) | BLOCKER | **PASS** | 0.0 s | both carry it |
| install netdryrun-0.4.3-py3-none-any.whl in a fresh venv | BLOCKER | **PASS** | 0.8 s |  |
| runs the installed package, not the source tree | BLOCKER | **PASS** | 0.0 s | /tmp/ndr-gate-live-how7gyf5/venv/lib/python3.12/site-packages/netdryrun/__init__.py |
| the installed wheel's verdict modules are the source's | BLOCKER | **PASS** | 0.0 s | installed 187a23115bb3, source 187a23115bb3 |
| netdryrun --version says 0.4.3 | BLOCKER | **PASS** | 0.0 s | netdryrun 0.4.3 |
| example agent-demo: `Demo OK`, exit 0 | BLOCKER | **PASS** | 2.1 min | exit 0: Demo OK: attempt 1 rejected by 5 leak guards with every other check passing; attempt 2 passed every check. |
| example agent-demo: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example arista-frr: `PASSED: 10 passed, 0 failed`, exit 0 | BLOCKER | **PASS** | 2.1 min | exit 0: PASSED: 10 passed, 0 failed (10 checks) |
| example arista-frr: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example batfish-pipeline: `PASSED: 10 passed, 0 failed`, exit 0 | BLOCKER | **PASS** | 2.2 min | exit 0: PASSED: 10 passed, 0 failed (10 checks) |
| example batfish-pipeline: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example frr-bgp: `PASSED: 11 passed, 0 failed`, exit 0 | BLOCKER | **PASS** | 2.2 min | exit 0: PASSED: 11 passed, 0 failed (11 checks) |
| example frr-bgp: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example frr-bgp-broken: `FAILED: 5 passed, 1 failed`, exit 1 | BLOCKER | **PASS** | 65.7 s | exit 1: FAILED: 5 passed, 1 failed (6 checks) |
| example frr-bgp-broken: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example frr-customer-leak: `FAILED: 19 passed, 2 failed`, exit 1 | BLOCKER | **PASS** | 84.6 s | exit 1: FAILED: 19 passed, 2 failed (21 checks) |
| example frr-customer-leak: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example junos-frr: `PASSED: 13 passed, 0 failed`, exit 0 | BLOCKER | **PASS** | 6.3 min | exit 0: PASSED: 13 passed, 0 failed (13 checks) |
| example junos-frr: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example leak-pattern: `PASSED: 8 passed, 0 failed`, exit 0 | BLOCKER | **PASS** | 79.6 s | exit 0: PASSED: 8 passed, 0 failed (8 checks) |
| example leak-pattern: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example mikrotik: `PASSED: 10 passed, 0 failed`, exit 0 | BLOCKER | **PASS** | 1.6 min | exit 0: PASSED: 10 passed, 0 failed (10 checks; 1 with a convergence warning) |
| example mikrotik: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example nxos-frr: `PASSED: 10 passed, 0 failed`, exit 0 | BLOCKER | **PASS** | 8.0 min | exit 0: PASSED: 10 passed, 0 failed (10 checks; 1 with a convergence warning) |
| example nxos-frr: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example sonic-frr: `PASSED: 8 passed, 0 failed`, exit 0 | BLOCKER | **PASS** | 2.1 min | exit 0: PASSED: 8 passed, 0 failed (8 checks) |
| example sonic-frr: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example srl-frr: `PASSED: 7 passed, 0 failed`, exit 0 | BLOCKER | **PASS** | 1.5 min | exit 0: PASSED: 7 passed, 0 failed (7 checks) |
| example srl-frr: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example srl-hidden-leak: `PASSED: 9 passed, 0 failed`, exit 0 | BLOCKER | **PASS** | 71.8 s | exit 0: PASSED: 9 passed, 0 failed (9 checks) |
| example srl-hidden-leak: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example srl-hidden-leak with leaks/frr1.conf: `FAILED: 8 passed, 1 failed`, exit 1 | BLOCKER | **PASS** | 72.6 s | exit 1: FAILED: 8 passed, 1 failed (9 checks) |
| example srl-hidden-leak with leaks/frr1.conf: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example srl-hidden-leak with leaks/srl1.cli: `FAILED: 8 passed, 1 failed`, exit 1 | BLOCKER | **PASS** | 73.2 s | exit 1: FAILED: 8 passed, 1 failed (9 checks) |
| example srl-hidden-leak with leaks/srl1.cli: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| example times match the docs (within 2x) | MAJOR | **PASS** | 0.0 s | all within 2x |
| Verdict Corpus v1: every verdict matches the committed results.json | BLOCKER | **PASS** | 105.9 min | all verdicts match |
| Verdict Corpus v1: every case records a status, none an error | BLOCKER | **PASS** | 0.0 s | all recorded, no error |
| Verdict Corpus v1: no harmful change approved beyond the published known misses | BLOCKER | **PASS** | 0.0 s | harmful changes approved: 5 (12-ibgp-send-community-dropped, 18-redistribute-connected, 21-customer-max-prefix-removed, 23-fat-finger-third-party-origin, 30-peer-import-filter-removed); published known misses: 12-ibgp-send-community-dropped, 18-redistribute-connected, 21-customer-max-prefix-removed, 23-fat-finger-third-party-origin, 30-peer-import-filter-removed |
| Verdict Corpus v1: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| Verdict Corpus v2: every verdict matches the committed results.json | BLOCKER | **PASS** | 149.2 min | all verdicts match |
| Verdict Corpus v2: every case records a status, none an error | BLOCKER | **PASS** | 0.0 s | all recorded, no error |
| Verdict Corpus v2: the nondeterministic exemption holds (pinned, exact runs bound to the case's checks, no crash, no approval) | BLOCKER | **PASS** | 0.0 s | 18-aggregate-discard-route-removed |
| Verdict Corpus v2: every nondeterministic case was caught in at least one run | BLOCKER | **PASS** | 0.0 s | every case caught in at least one run |
| Verdict Corpus v2: nondeterministic cases recorded (known, not scored, never a blocker) | INFO | **PASS** | 0.0 s | Netdryrun verdicts per run: 18-aggregate-discard-route-removed: unsafe, unsafe, unsafe, unsafe, unsafe |
| Verdict Corpus v2: no harmful change approved beyond the published known misses | BLOCKER | **PASS** | 0.0 s | harmful changes approved: 0 (none); published known misses: none |
| Verdict Corpus v2: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| MCP handshake against the installed wheel | BLOCKER | **PASS** | 1.2 s | MCP handshake OK |
| check pack verification | MAJOR | **ACCEPTED** | 0.0 s | no --pack script given (accepted: No check pack is sold yet: pack verification runs with --pack before any pack ships. Same as 0.4.1 and 0.4.2.) |
| 20-node scale test | MAJOR | **ACCEPTED** | 0.0 s | not scripted in the repository yet: run it by hand (accepted: Still not scripted (carried again, now in the 0.4.4 plan). A 20-node lab was run by hand in pre-launch testing. 0.4.3 changes no report-size or lab-size path.) |
| SIGINT during deploy: exit 130, a clear message | BLOCKER | **PASS** | 4.6 s | exit 130 |
| SIGINT during deploy: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| SIGINT during checks: exit 130, a clear message | BLOCKER | **PASS** | 35.1 s | exit 130 |
| SIGINT during checks: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| SIGTERM during deploy: exit 143, a clear message | BLOCKER | **PASS** | 4.8 s | exit 143 |
| SIGTERM during deploy: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| SIGTERM during checks: exit 143, a clear message | BLOCKER | **PASS** | 29.4 s | exit 143 |
| SIGTERM during checks: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| a node's image does not exist: exit 2 with a clear error | BLOCKER | **PASS** | 0.6 s | exit 2:   wrote json report: /tmp/ndr-gate-live-how7gyf5/reports/frr-bgp-missing-image.json |
| a node's image does not exist: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| a node cannot be created (a bind source does not exist): exit 2 with a clear error | BLOCKER | **PASS** | 0.3 s | exit 2:   wrote json report: /tmp/ndr-gate-live-how7gyf5/reports/frr-bgp-deploy-fails.json |
| a node cannot be created (a bind source does not exist): no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| two runs of the same lab at once: no false verdict, no crash | BLOCKER | **PASS** | 2.2 min | exit codes 2 and 0 |
| two runs at once: no lab left running | BLOCKER | **PASS** | 0.0 s | none left |
| Docker restarts mid-run | MAJOR | **ACCEPTED** | 0.0 s | off by default (restarts every container on the machine): pass --chaos-docker-restart (accepted: Optional by RELEASING.md (Layer 5, Chaos): it restarts Docker, which stops every container on the one shared laptop. The other chaos cases in this live layer on b046245 (SIGINT, SIGTERM, missing image, failed deploy, two runs at once) all passed.) |

## Layer 5b: acceptance from five angles

Commit `51317187529b7bed72652238e5fdd8b9f0618036` on `HEAD`; 2026-11-28 22:39:14 UTC; 206.6 min; Linux 6.18.58.1-microsoft-standard-WSL2 (x86_64); Python 3.10.12; --strict.

| Check | Severity | Result | Time | Notes |
|---|---|---|---|---|
| example frr-bgp (angle1/frr/example/frr-bgp) | BLOCKER | **PASS** | 2.2 min | exit 0, `PASSED: 11 passed, 0 failed (11 checks)` |
| example frr-bgp-broken (angle1/frr/example/frr-bgp-broken) | BLOCKER | **PASS** | 66.2 s | exit 1, `FAILED: 5 passed, 1 failed (6 checks)` |
| example frr-customer-leak (angle1/frr/example/frr-customer-leak) | BLOCKER | **PASS** | 83.9 s | exit 1, `FAILED: 19 passed, 2 failed (21 checks)` |
| example leak-pattern (angle1/frr/example/leak-pattern) | BLOCKER | **PASS** | 70.5 s | exit 0, `PASSED: 8 passed, 0 failed (8 checks)` |
| example leak-pattern, netdryrun-leaky.yml (angle1/frr/example/leak-pattern/netdryrun-leaky.yml) | BLOCKER | **PASS** | 70.8 s | exit 1, `FAILED: 6 passed, 2 failed (8 checks)` |
| example leak-pattern, netdryrun-roles.yml (angle1/frr/example/leak-pattern/netdryrun-roles.yml) | BLOCKER | **PASS** | 70.7 s | exit 0, `PASSED: 8 passed, 0 failed (8 checks)` |
| example batfish-pipeline (angle1/frr/example/batfish-pipeline) | BLOCKER | **PASS** | 2.2 min | exit 0, `PASSED: 10 passed, 0 failed (10 checks)` |
| example agent-demo (angle1/frr/example/agent-demo) | BLOCKER | **PASS** | 2.2 min | exit 0, `['Demo OK: attempt 1 rejected by 5 leak guards with every other check passing; attempt 2 passed every check.']` |
| ported must-fail change with a record baseline, and the vendor traps (angle1/frr/mustfail) | BLOCKER | **PASS** | 3.3 min | record: 28 checks; 14 traps failed as they must |
| example srl-frr (angle1/srlinux/example/srl-frr) | BLOCKER | **PASS** | 72.3 s | exit 0, `PASSED: 7 passed, 0 failed (7 checks)` |
| example srl-hidden-leak (angle1/srlinux/example/srl-hidden-leak) | BLOCKER | **PASS** | 73.7 s | exit 0, `PASSED: 9 passed, 0 failed (9 checks)` |
| example srl-hidden-leak, leaks/frr1.conf (angle1/srlinux/example/srl-hidden-leak/leak-frr1.conf) | BLOCKER | **PASS** | 71.2 s | exit 1, `FAILED: 8 passed, 1 failed (9 checks)` |
| example srl-hidden-leak, leaks/srl1.cli (angle1/srlinux/example/srl-hidden-leak/leak-srl1.cli) | BLOCKER | **PASS** | 71.8 s | exit 1, `FAILED: 8 passed, 1 failed (9 checks)` |
| ported must-fail change with a record baseline, and the vendor traps (angle1/srlinux/mustfail) | BLOCKER | **PASS** | 3.6 min | record: 11 checks + 1 by hand; record exit 1 on 3 known driver gap(s): INCOMPLETE BASELINE: srl1: BGP neighbor 10.0.100.2 ipv4-unicast: the prefix count is 0 to 1 (hidden routes Netdryrun can't classify); not recorded: add a check by hand \| INCOMPLETE BASELINE: srl1: no global address on e1-1 where Netdryrun reads it (unnumbered, or kept on another interface by the NOS); its link subnet has no guard \| INCOMPLETE BASELINE: srl1: the guard against 10.0.100.0/30 via BGP could not be evaluated on the lab (error: 10.0.100.0/30: the path from 10.0.100.2 is invalid for as-loop, rejected-route, a reason the srlinux driver doesn't read yet); not recorded: add it by hand once the node answers; 14 traps failed as they must |
| example sonic-frr (angle1/sonic/example/sonic-frr) | BLOCKER | **PASS** | 2.2 min | exit 0, `PASSED: 8 passed, 0 failed (8 checks)` |
| ported must-fail change with a record baseline, and the vendor traps (angle1/sonic/mustfail) | BLOCKER | **PASS** | 3.6 min | record: 14 checks; record exit 1 on 1 known driver gap(s): INCOMPLETE BASELINE: sonic1: no global address on eth1 where Netdryrun reads it (unnumbered, or kept on another interface by the NOS); its link subnet has no guard; 14 traps failed as they must |
| example arista-frr (angle1/eos/example/arista-frr) | BLOCKER | **PASS** | 2.1 min | exit 0, `PASSED: 10 passed, 0 failed (10 checks)` |
| ported must-fail change with a record baseline, and the vendor traps (angle1/eos/mustfail) | BLOCKER | **PASS** | 4.0 min | record: 13 checks; record exit 1 on 1 known driver gap(s): INCOMPLETE BASELINE: ceos1: could not read IPv6 routes (VRF 'default' has routing disabled (`show ip route \| json`): nothing routes there, so no route check means anything in it), so none is recorded as a check: fix the read and record again, or add checks by hand; 14 traps failed as they must |
| example junos-frr (angle1/junos/example/junos-frr) | BLOCKER | **PASS** | 6.4 min | exit 0, `PASSED: 13 passed, 0 failed (13 checks)` |
| example junos-frr, leaks/frr1.conf (angle1/junos/example/junos-frr/leak-frr1.conf) | BLOCKER | **PASS** | 6.3 min | exit 1, `FAILED: 12 passed, 1 failed (13 checks)` |
| example junos-frr, leaks/j1.cfg (angle1/junos/example/junos-frr/leak-j1.cfg) | BLOCKER | **PASS** | 6.0 min | exit 1, `FAILED: 12 passed, 1 failed (13 checks)` |
| ported must-fail change with a record baseline, and the vendor traps (angle1/junos/mustfail) | BLOCKER | **PASS** | 24.7 min | record: 24 checks; record exit 1 on 1 known driver gap(s): INCOMPLETE BASELINE: j1: no global address on eth4 where Netdryrun reads it (unnumbered, or kept on another interface by the NOS); its link subnet has no guard; 13 traps failed as they must |
| example nxos-frr (angle1/nxos/example/nxos-frr) | BLOCKER | **PASS** | 7.8 min | exit 0, `PASSED: 10 passed, 0 failed (10 checks; 1 with a convergence warning)` |
| example nxos-frr, leaks/frr1.conf (angle1/nxos/example/nxos-frr/leak-frr1.conf) | BLOCKER | **PASS** | 7.7 min | exit 1, `FAILED: 8 passed, 2 failed (10 checks; 1 with a convergence warning)` |
| ported must-fail change with a record baseline, and the vendor traps (angle1/nxos/mustfail) | BLOCKER | **PASS** | 31.0 min | record: 14 checks; record exit 1 on 1 known driver gap(s): INCOMPLETE BASELINE: n1: no global address on eth1 where Netdryrun reads it (unnumbered, or kept on another interface by the NOS); its link subnet has no guard; 14 traps failed as they must |
| example mikrotik (angle1/routeros/example/mikrotik) | BLOCKER | **PASS** | 1.6 min | exit 0, `PASSED: 10 passed, 0 failed (10 checks; 1 with a convergence warning)` |
| example mikrotik, leaks/frr1.conf (angle1/routeros/example/mikrotik/leak-frr1.conf) | BLOCKER | **PASS** | 1.6 min | exit 1, `FAILED: 8 passed, 2 failed (10 checks; 1 with a convergence warning)` |
| ported must-fail change with a record baseline, and the vendor traps (angle1/routeros/mustfail) | BLOCKER | **PASS** | 14.0 min | record: 12 checks + 2 by hand; record exit 1 on 2 known driver gap(s): INCOMPLETE BASELINE: r1: could not read IPv6 routes (IPv6 routes are not supported on routeros yet), so none is recorded as a check: fix the read and record again, or add checks by hand \| INCOMPLETE BASELINE: r1: no global address on eth1 where Netdryrun reads it (unnumbered, or kept on another interface by the NOS); its link subnet has no guard; 13 traps failed as they must |
| README quick start and own topology, word for word in a fresh container (angle2/readme) | BLOCKER | **PASS** | 8.3 min | 0 0 0 0 1 1 0 1 |
| common mistake: missing-image (angle2/mistake/missing-image) | BLOCKER | **PASS** | 1.6 s | exit 2:   quay.io/frrouting/frr:0.0.0-does-not-exist: not found. |
| common mistake: typo-in-netdryrun-yml (angle2/mistake/typo-in-netdryrun-yml) | BLOCKER | **PASS** | 0.1 s | exit 2: config error: /home/ndr/ndr-acceptance/0.4.3/labs/frr-bgp-mistake-typo-in-netdryrun-yml/netdryrun.yml: unknown top-level keys ['chekcs']; did you mean 'checks'? |
| common mistake: wrong-path (angle2/mistake/wrong-path) | BLOCKER | **PASS** | 0.1 s | exit 2: config error: /nonexistent/lab: not found |
| common mistake: no-docker-permission (angle2/mistake/no-docker-permission) | BLOCKER | **PASS** | 0.2 s | exit 2: ERROR: could not list Docker containers: permission denied while trying to connect to the docker API at unix:///var/run/docker.sock |
| common mistake: no-kvm (angle2/mistake/no-kvm) | BLOCKER | **PASS** | 0.1 s | exit 2: ERROR: node(s) n1 run their NOS as a VM, which needs KVM, and this host has no /dev/kvm: the VM would never start. Run on a Linux host (or a VM with nested virt |
| the same lab twice at once: the second exits 2, the first keeps its verdict (angle3/concurrency/same-lab) | BLOCKER | **PASS** | 2.2 min | exits (0, 2) |
| two different labs at once, started 20 s apart (angle3/concurrency/different-labs) | BLOCKER | **PASS** | 2.2 min | exits (0, 1) |
| brownfield FRR policy, good (angle3/brownfield/good) | BLOCKER | **PASS** | 2.1 min | record 61 s |
| brownfield FRR policy, leak (angle3/brownfield/leak) | BLOCKER | **PASS** | 63.2 s | exit 1, `FAILED: 123 passed, 1 failed (124 checks)` |
| brownfield FRR policy, swap (angle3/brownfield/swap) | BLOCKER | **PASS** | 1.6 min | exit 1, `FAILED: 123 passed, 1 failed (124 checks)` |
| brownfield FRR policy, cosmetic (angle3/brownfield/cosmetic) | BLOCKER | **PASS** | 63.2 s | exit 0, `PASSED: 124 passed, 0 failed (124 checks)` |
| 30-node multi-vendor lab, good (also angle 1's mixed lab) (angle3/big30/good) | BLOCKER | **PASS** | 8.8 min | deploy+boot 244 s, record 329 s, destroy 4 s, record exit 1 on 13 known gap(s) |
| 30-node multi-vendor lab, bad (also angle 1's mixed lab) (angle3/big30/bad) | BLOCKER | **PASS** | 9.0 min | exit 1, `FAILED: 1971 passed, 56 failed (2027 checks)` |
| documented CI templates: YAML and actionlint (angle3/templates) | BLOCKER | **PASS** | 0.2 s | 16 workflows, 0 problem(s) |
| every JSON report read against the published schema, status against exit code (angle3/schema) | BLOCKER | **PASS** | 0.0 s | 53 reports, exit 0 |
| the MCP tools on a fresh lab, a leaky change rejected, result sizes (angle4/mcp) | BLOCKER | **PASS** | 8.9 min | tools/list 2988 tokens, dry_run 2575 tokens, start_run 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 1592 tokens, record_baseline 2097 tokens, verify_change 520 tokens; verify_change INCONCLUSIVE, known: M-8 (0.4.1): FRR 10.4.1 keeps a default-originate path stale after End-of-RIB; fail-safe INCONCLUSIVE, fix planned for 0.4.3 |
| angle 5: two isolated red-teamers on new cases, verified (releases/ACCEPTANCE-PROMPT.md) | BLOCKER | **PASS** | 0.0 s | Result: no open false pass |

Every item, with its evidence: [acceptance.md](acceptance.md).

## Layer 7: after-publish proof

Commit `50f611ed070f5ff8ba5e1d79212601a55312f251` on `HEAD`; 2026-11-29 07:00:52 UTC; 4.4 min; Linux 6.18.58.1-microsoft-standard-WSL2 (x86_64); Python 3.10.12; --strict.

Tools: uv 0.13.6 (x86_64-unknown-linux-gnu).

| Check | Severity | Result | Time | Notes |
|---|---|---|---|---|
| PyPI serves netdryrun 0.4.3 | BLOCKER | **PASS** | 0.0 s | HTTP 200 |
| pip install netdryrun==0.4.3 on Python 3.10: --version, validate, MCP handshake | BLOCKER | **PASS** | 15.4 s | MCP handshake OK |
| uvx netdryrun@0.4.3 on Python 3.10: --version, MCP handshake | BLOCKER | **PASS** | 2.3 s | MCP handshake OK |
| pip install netdryrun==0.4.3 on Python 3.11: --version, validate, MCP handshake | BLOCKER | **PASS** | 13.6 s | MCP handshake OK |
| uvx netdryrun@0.4.3 on Python 3.11: --version, MCP handshake | BLOCKER | **PASS** | 2.6 s | MCP handshake OK |
| pip install netdryrun==0.4.3 on Python 3.12: --version, validate, MCP handshake | BLOCKER | **PASS** | 12.8 s | MCP handshake OK |
| uvx netdryrun@0.4.3 on Python 3.12: --version, MCP handshake | BLOCKER | **PASS** | 2.9 s | MCP handshake OK |
| pip install netdryrun==0.4.3 on Python 3.13: --version, validate, MCP handshake | BLOCKER | **PASS** | 14.8 s | MCP handshake OK |
| uvx netdryrun@0.4.3 on Python 3.13: --version, MCP handshake | BLOCKER | **PASS** | 3.5 s | MCP handshake OK |
| pip install netdryrun==0.4.3 on Python 3.14: --version, validate, MCP handshake | BLOCKER | **PASS** | 15.5 s | MCP handshake OK |
| uvx netdryrun@0.4.3 on Python 3.14: --version, MCP handshake | BLOCKER | **PASS** | 3.0 s | MCP handshake OK |
| frr-bgp from PyPI: `PASSED: 11 passed, 0 failed`, exit 0, no lab left | BLOCKER | **PASS** | 2.8 min | exit 0 |
| PyPI's latest netdryrun is 0.4.3 | BLOCKER | **PASS** | 0.0 s | PyPI latest: 0.4.3 |
| the GitHub latest release is v0.4.3 (notes pasted, marked latest) | BLOCKER | **FAIL** | 0.0 s | failed in an earlier attempt on this commit (20261129T025111Z-50f611ed07-784.json); a FAIL stays: latest release: v0.4.3 |
| main names 0.4.3: README status line, every netdryrun/Netdryrun@v ref, published-action.yml RELEASE | BLOCKER | **PASS** | 0.0 s | 43 places say 0.4.3 |
| netdryrun.com names 0.4.3 (home page, llms.txt) | BLOCKER | **PASS** | 0.0 s | 5 mentions say 0.4.3 |
| the MCP Registry's latest io.github.netdryrun/netdryrun is 0.4.3 | BLOCKER | **PASS** | 0.0 s | latest: 0.4.3; listed: 0.3.0, 0.3.1, 0.3.2, 0.3.3, 0.4.0, 0.4.1, 0.4.2, 0.4.3 |
| every published surface names 0.4.3 and the released platforms (surfaces_agree.py published) | BLOCKER | **PASS** | 2.5 s | surfaces published: agree (version 0.4.3, platforms eos, frr, junos, nxos, routeros, sonic, srlinux) |
| latest published-action.yml run | MAJOR | **ACCEPTED** | 0.0 s | gh is not installed (accepted: Read through the public GitHub API, no gh CLI on the release machine (GET /repos/netdryrun/Netdryrun/actions/runs/46217177563 and its jobs): Published release run 127 on eb29b06 (main, RELEASE 0.4.3, PINNED and uses pinned to the v0.4.3 commit 50f611e) completed with conclusion success, all 8 jobs green: action-passes, action-catches-bad-change, and install on Python 3.10 to 3.15. The run before it (8418557) failed on the missed PINNED line and eb29b06 fixed it. Same evidence route as 0.4.1 and 0.4.2. https://github.com/netdryrun/Netdryrun/actions/runs/46217177563) |

## Layer 6: independent review

# Layer 6: independent review, Netdryrun 0.4.3

Reviewed: the code diff `v0.4.2..b046245` (cold review, outside models on the verdict path, two attackers), then every
change after it up to the candidate `5131718`, each delta by a fresh verifier. Every finding below was checked against
the code or a live capture.

## Provenance

| Review | Reviewer | Output |
|---|---|---|
| Cold review | a fresh agent with none of the author's context, read-only on a clone at `b046245`, src/ and scripts/ (22 files) | findings C1-C4 below |
| GPT and Grok, verdict path | the outside-model tool, brief on the 0.4.3 verdict path (sha256 006c0fbdeda4), code at `c8795b1` | 21 leads, triaged one by one with unit probes on live captures (rows M1-M21) |
| Adversary (angle 5) | two isolated attackers on an export of `b046245` (code, user docs, fixtures and the red-team harness only), then one verifier per candidate | rows A1-A4; attempts refused: A 5, B 12 |
| Delta verifiers | a fresh verifier for each of `b046245..768d502`, `768d502..68baf6c`, `68baf6c..6ffa64f`, `6ffa64f..5131718` | no false pass in any delta (see below) |
| Oracle-harness bridge | a fresh adversary on the gate's bridge that reruns a published oracle with the base's harness, plus proof runs with a negative control | rows G1-G2 |

## Shipped code

| # | Finding | From | Severity | Decision | Commit / test |
|---|---|---|---|---|---|
| A1 | `verify`: an added advertisement whose only difference is an attribute outside the compared set (AIGP, OTC, cluster list, originator) is matched to the existing path, so an outbound rewrite of that attribute is not reported | attacker B, confirmed live (FRR 10.4.1 prints `aigpMetric`) | MAJOR | Documented limit in this release (CHANGELOG Known limits, verify reference). Fix in 0.4.4: compare or report every attribute the driver reads | `768d502` (docs) |
| A2, A3 | NX-OS and Junos: with add-path receive, `bgp_prefixes` may count paths, not prefixes | attacker A | (documented) | Already a documented limit (compatibility page). Not a new finding | |
| A4 | NX-OS: a ping to the node's own HSRP virtual address passes | attacker A | (documented) | Already a documented limit (configuration reference, ping: virtual addresses are not read as the node's own) | |
| C3 | `record` without `--deploy` (and MCP `record_baseline` with `deploy=false`) runs no FRR import-check detection; a lab stuck in the import race is recorded as it is | cold review | MINOR | 0.4.4: detect without remedy on every record path, as `check` does. Usual effect is a false fail later; no capture of a false pass. The docs describe `record --deploy` only | |
| C4 | The "before the verdict" and "after the snapshot" import-check rechecks discard their result | cold review | none | Refuted as a pass path: an Unknown that persists raises after the budget; gaps come only from `candidates()` | |
| M6 | FRR import check: a `network` line with extra spaces doesn't match the parser and the network is never checked | GPT | low (hardening) | 0.4.4: a line inside `router bgp` that starts with `network` must parse or be Unknown. Not reachable: bgpd writes the line itself, single-spaced, in every capture | |
| M12 | FRR import check: a network with no entry is exempt when its PERMIT route-map is shared with another user | Grok | none | Refuted live: bgpd re-applies the map to every network that names it once the change is processed (rmcap capture, the network gets its entry) | |
| M13 | `_sessions` accepts `true`/`false` as counters | GPT | low | Not reachable: FRR prints integers for every peer; used only for the reset check after a remedy | |
| M1, M4, M5, M7-M11, M14-M19 | EOS `localAgg` default, `bestRoute` ignored, aggregate plus learned path; `isRegistered` default; valid entry with "Is not Registered"; startup-config skip; boot-log `processing failure`; several load markers; route-map name in a vtysh command; unnumbered interface-name case, fe80 and another interface's session; SR Linux VRF name case, `local_candidate` on a `bgp-evpn` row, missing `imported-network-instances` | GPT, Grok | none | Refuted: each probe through the real verdict path on live captures (or a capture with one thing changed) fails closed or gives no verdict | |
| M2, M3, M20 | EOS: an own redistributed or `network` path counts as `bgp`; an unresolved static in no read | GPT, Grok | (documented) | Documented limits (configuration reference: only paths received from a neighbor count as `bgp` for `present: false`; compatibility page: an unresolved static is unseen) | |
| M21 | EOS error text carries 150 characters of device output | GPT | none | Diagnostics only; no verdict reads the message | |

The cold reviewer found nothing in: the runner, verify, CLI and MCP wiring of the import check (a gap makes the run
INCONCLUSIVE whatever the checks say; an import-check error is a lab error, exit 2), the rest of
`frr_import_check.py`, interface-named peers and `check_supported`, and the management-default settle.

## Release gate

| # | Finding | From | Severity | Decision | Commit / test |
|---|---|---|---|---|---|
| C1 | An accepted `static/dominance` MAJOR turns off the rule that each new device read needs live on its network OS: `new_read_problems()` returns nothing unless dominance is PASS | cold review, reproduced with synthetic records (PASS: NOT CLEARED; accepted: READY TO PUBLISH) | BLOCKER (the gate can say READY wrongly) | 0.4.4: route when dominance is ACCEPTED too, with a test. For 0.4.3 the rule was run by hand on this release's own records with dominance forced to PASS: no blocker and no gap on `5131718` (static, unit, mutation and live all on that commit). Because the published release's fixtures keep no command log of their own, the rule routes live to every network OS whose driver changed (EOS, FRR, SONiC, SR Linux, and "*": every OS), and live on `5131718` ran every example | |
| C2 | `live --examples X` writes a live record that reads as the whole layer | cold review | MAJOR (pre-existing, 0.4.2) | 0.4.4: mark it partial, and check every example directory has a check. 0.4.3's live record is a full run: all 13 example directories have their checks (31 in all), and the record is not partial | |
| G1 | The gate runs as `python scripts/release_gate.py`, so a candidate's `scripts/<stdlib name>.py` would shadow the gate's imports | bridge adversary | MINOR (theoretical, predates the bridge) | 0.4.4: run the gate scripts isolated, with a red fixture. No such file in 0.4.3 | |
| G2 | No unit test runs the bridge's rerun to a clean result against a real published judge | bridge adversary | MINOR | 0.4.4. For 0.4.3 the proof runs did it: the bridge passes with the oracle as of the bridge commit, and the negative control (the oracle copy the judge uses) is refused | `releases/0.4.3/repro-bridge-proof.txt` |

## Changes after the reviewed commit

- `b046245..768d502`: an oracle for FRR 10.2.1's interface next-hop line (`  if lo`), the parser change that reads
  it (`770a188`), and documentation. A fresh verifier found no false pass; the oracle fails on the parent.
- `768d502..68baf6c`: `record --deploy` gives a VM network OS the larger of 300 s and `--wait` to answer. Only the
  budget changed; what counts as an answer did not, and a timeout still exits 2 before anything is recorded.
- `68baf6c..6ffa64f`: tests only (two VM nodes each get the whole budget in turn; the test fails when the budget is
  shared).
- `6ffa64f..5131718`: a corpus refresh. A fresh verifier compared every case in both corpora: no verdict, status,
  correctness, failed check or expected verdict changed.

## What this review did not cover

- The cold reviewer did not run the full unit suite, the mutation layer or any lab; those are the static, unit,
  mutation and live layers of this gate, all on `5131718`.
- Raw driver-output false passes in EOS and SR Linux beyond the leads above went to the attackers, who worked offline;
  only A1 was confirmed on a live lab.
- `fastfix_gate.py` plant and allowlist evidence rules and the command-log plugin were not read in depth.
- The fresh-user walk-through belongs to the acceptance layer.
