# Acceptance from five angles: Netdryrun 0.4.3

Written by `scripts/acceptance.py` (Layer 5b, [RELEASING.md](../../RELEASING.md)). Angle 5 (the adversary) is recorded by hand in `acceptance-adversary.md` ([prompt](../ACCEPTANCE-PROMPT.md)).

Commit `51317187529b7bed72652238e5fdd8b9f0618036`; started 2026-11-28 22:39:14 UTC. **ACCEPTED**: 45 pass, 0 fail, 0 not covered.

## Angle 1: each network OS

| Item | Driver | Result | Expected | Got | Time | Note |
|---|---|---|---|---|---|---|
| example frr-bgp | frr | **pass** | exit 0, `PASSED: 11 passed, 0 failed` | exit 0, `PASSED: 11 passed, 0 failed (11 checks)` | 132 s |  |
| example frr-bgp-broken | frr | **pass** | exit 1, `FAILED: 5 passed, 1 failed` | exit 1, `FAILED: 5 passed, 1 failed (6 checks)` | 66 s |  |
| example frr-customer-leak | frr | **pass** | exit 1, `FAILED: 19 passed, 2 failed` | exit 1, `FAILED: 19 passed, 2 failed (21 checks)` | 84 s |  |
| example leak-pattern | frr | **pass** | exit 0, `PASSED: 8 passed, 0 failed` | exit 0, `PASSED: 8 passed, 0 failed (8 checks)` | 71 s |  |
| example leak-pattern, netdryrun-leaky.yml | frr | **pass** | exit 1, `FAILED: 6 passed, 2 failed` | exit 1, `FAILED: 6 passed, 2 failed (8 checks)` | 71 s |  |
| example leak-pattern, netdryrun-roles.yml | frr | **pass** | exit 0, `PASSED: 8 passed, 0 failed` | exit 0, `PASSED: 8 passed, 0 failed (8 checks)` | 71 s |  |
| example batfish-pipeline | frr | **pass** | exit 0, `PASSED: 10 passed, 0 failed` | exit 0, `PASSED: 10 passed, 0 failed (10 checks)` | 131 s |  |
| example agent-demo | frr | **pass** | `Demo OK`, exit 0 | exit 0, `['Demo OK: attempt 1 rejected by 5 leak guards with every other check passing; attempt 2 passed every check.']` | 134 s |  |
| ported must-fail change with a record baseline, and the vendor traps | frr | **pass** | baseline passes, traps fail, the change fails (exit 1) | exit 1, `FAILED: 26 passed, 2 failed (28 checks)` | 198 s | record: 28 checks; 14 traps failed as they must |
| example srl-frr | srlinux | **pass** | exit 0, `PASSED: 7 passed, 0 failed` | exit 0, `PASSED: 7 passed, 0 failed (7 checks)` | 72 s |  |
| example srl-hidden-leak | srlinux | **pass** | exit 0, `PASSED: 9 passed, 0 failed` | exit 0, `PASSED: 9 passed, 0 failed (9 checks)` | 74 s |  |
| example srl-hidden-leak, leaks/frr1.conf | srlinux | **pass** | exit 1, `FAILED: 8 passed, 1 failed` | exit 1, `FAILED: 8 passed, 1 failed (9 checks)` | 71 s |  |
| example srl-hidden-leak, leaks/srl1.cli | srlinux | **pass** | exit 1, `FAILED: 8 passed, 1 failed` | exit 1, `FAILED: 8 passed, 1 failed (9 checks)` | 72 s |  |
| ported must-fail change with a record baseline, and the vendor traps | srlinux | **pass** | baseline passes, traps fail, the change fails (exit 1) | exit 1, `FAILED: 11 passed, 1 failed (12 checks)` | 215 s | record: 11 checks + 1 by hand; record exit 1 on 3 known driver gap(s): INCOMPLETE BASELINE: srl1: BGP neighbor 10.0.100.2 ipv4-unicast: the prefix count is 0 to 1 (hidden routes Netdryrun can't classify); not recorded: add a check by hand \| INCOMPLETE BASELINE: srl1: no global address on e1-1 where Netdryrun reads it (unnumbered, or kept on another interface by the NOS); its link subnet has no guard \| INCOMPLETE BASELINE: srl1: the guard against 10.0.100.0/30 via BGP could not be evaluated on the lab (error: 10.0.100.0/30: the path from 10.0.100.2 is invalid for as-loop, rejected-route, a reason the srlinux driver doesn't read yet); not recorded: add it by hand once the node answers; 14 traps failed as they must |
| example sonic-frr | sonic | **pass** | exit 0, `PASSED: 8 passed, 0 failed` | exit 0, `PASSED: 8 passed, 0 failed (8 checks)` | 134 s |  |
| ported must-fail change with a record baseline, and the vendor traps | sonic | **pass** | baseline passes, traps fail, the change fails (exit 1) | exit 1, `FAILED: 13 passed, 1 failed (14 checks)` | 216 s | record: 14 checks; record exit 1 on 1 known driver gap(s): INCOMPLETE BASELINE: sonic1: no global address on eth1 where Netdryrun reads it (unnumbered, or kept on another interface by the NOS); its link subnet has no guard; 14 traps failed as they must |
| example arista-frr | eos | **pass** | exit 0, `PASSED: 10 passed, 0 failed` | exit 0, `PASSED: 10 passed, 0 failed (10 checks)` | 123 s |  |
| ported must-fail change with a record baseline, and the vendor traps | eos | **pass** | baseline passes, traps fail, the change fails (exit 1) | exit 1, `FAILED: 12 passed, 1 failed (13 checks)` | 242 s | record: 13 checks; record exit 1 on 1 known driver gap(s): INCOMPLETE BASELINE: ceos1: could not read IPv6 routes (VRF 'default' has routing disabled (`show ip route \| json`): nothing routes there, so no route check means anything in it), so none is recorded as a check: fix the read and record again, or add checks by hand; 14 traps failed as they must |
| example junos-frr | junos | **pass** | exit 0, `PASSED: 13 passed, 0 failed` | exit 0, `PASSED: 13 passed, 0 failed (13 checks)` | 386 s |  |
| example junos-frr, leaks/frr1.conf | junos | **pass** | exit 1, `FAILED: 12 passed, 1 failed` | exit 1, `FAILED: 12 passed, 1 failed (13 checks)` | 375 s |  |
| example junos-frr, leaks/j1.cfg | junos | **pass** | exit 1, `FAILED: 12 passed, 1 failed` | exit 1, `FAILED: 12 passed, 1 failed (13 checks)` | 360 s |  |
| ported must-fail change with a record baseline, and the vendor traps | junos | **pass** | baseline passes, traps fail, the change fails (exit 1) | exit 1, `FAILED: 23 passed, 1 failed (24 checks)` | 1482 s | record: 24 checks; record exit 1 on 1 known driver gap(s): INCOMPLETE BASELINE: j1: no global address on eth4 where Netdryrun reads it (unnumbered, or kept on another interface by the NOS); its link subnet has no guard; 13 traps failed as they must |
| example nxos-frr | nxos | **pass** | exit 0, `PASSED: 10 passed, 0 failed` | exit 0, `PASSED: 10 passed, 0 failed (10 checks; 1 with a convergence warning)` | 468 s |  |
| example nxos-frr, leaks/frr1.conf | nxos | **pass** | exit 1, `FAILED: 8 passed, 2 failed` | exit 1, `FAILED: 8 passed, 2 failed (10 checks; 1 with a convergence warning)` | 463 s |  |
| ported must-fail change with a record baseline, and the vendor traps | nxos | **pass** | baseline passes, traps fail, the change fails (exit 1) | exit 1, `FAILED: 13 passed, 1 failed (14 checks; 1 with a convergence warning)` | 1857 s | record: 14 checks; record exit 1 on 1 known driver gap(s): INCOMPLETE BASELINE: n1: no global address on eth1 where Netdryrun reads it (unnumbered, or kept on another interface by the NOS); its link subnet has no guard; 14 traps failed as they must |
| example mikrotik | routeros | **pass** | exit 0, `PASSED: 10 passed, 0 failed` | exit 0, `PASSED: 10 passed, 0 failed (10 checks; 1 with a convergence warning)` | 95 s |  |
| example mikrotik, leaks/frr1.conf | routeros | **pass** | exit 1, `FAILED: 8 passed, 2 failed` | exit 1, `FAILED: 8 passed, 2 failed (10 checks; 1 with a convergence warning)` | 96 s |  |
| ported must-fail change with a record baseline, and the vendor traps | routeros | **pass** | baseline passes, traps fail, the change fails (exit 1) | exit 1, `FAILED: 12 passed, 2 failed (14 checks; 1 with a convergence warning)` | 839 s | record: 12 checks + 2 by hand; record exit 1 on 2 known driver gap(s): INCOMPLETE BASELINE: r1: could not read IPv6 routes (IPv6 routes are not supported on routeros yet), so none is recorded as a check: fix the read and record again, or add checks by hand \| INCOMPLETE BASELINE: r1: no global address on eth1 where Netdryrun reads it (unnumbered, or kept on another interface by the NOS); its link subnet has no guard; 13 traps failed as they must |

## Angle 2: the end user

| Item | Driver | Result | Expected | Got | Time | Note |
|---|---|---|---|---|---|---|
| README quick start and own topology, word for word in a fresh container | - | **pass** | 0 0 0 0 1 1 0 1 | 0 0 0 0 1 1 0 1 | 500 s |  |
| common mistake: missing-image | - | **pass** | exit 2, a message, no lab left | exit 2:   quay.io/frrouting/frr:0.0.0-does-not-exist: not found. | 2 s |  |
| common mistake: typo-in-netdryrun-yml | - | **pass** | exit 2, a message, no lab left | exit 2: config error: /home/ndr/ndr-acceptance/0.4.3/labs/frr-bgp-mistake-typo-in-netdryrun-yml/netdryrun.yml: unknown top-level keys ['chekcs']; did you mean 'checks'? | 0 s |  |
| common mistake: wrong-path | - | **pass** | exit 2, a message, no lab left | exit 2: config error: /nonexistent/lab: not found | 0 s |  |
| common mistake: no-docker-permission | - | **pass** | exit 2, a message, no lab left | exit 2: ERROR: could not list Docker containers: permission denied while trying to connect to the docker API at unix:///var/run/docker.sock | 0 s |  |
| common mistake: no-kvm | - | **pass** | exit 2, a message, no lab left | exit 2: ERROR: node(s) n1 run their NOS as a VM, which needs KVM, and this host has no /dev/kvm: the VM would never start. Run on a Linux host (or a VM with nested virt | 0 s |  |

## Angle 3: the system integrator

| Item | Driver | Result | Expected | Got | Time | Note |
|---|---|---|---|---|---|---|
| the same lab twice at once: the second exits 2, the first keeps its verdict | - | **pass** | exits (0, 2) | exits (0, 2) | 131 s |  |
| two different labs at once, started 20 s apart | - | **pass** | exits (0, 1) | exits (0, 1) | 131 s |  |
| brownfield FRR policy, good | frr | **pass** | exit 0 | exit 0, `PASSED: 124 passed, 0 failed (124 checks)` | 124 s | record 61 s |
| brownfield FRR policy, leak | frr | **pass** | exit 1 | exit 1, `FAILED: 123 passed, 1 failed (124 checks)` | 63 s |  |
| brownfield FRR policy, swap | frr | **pass** | exit 1 | exit 1, `FAILED: 123 passed, 1 failed (124 checks)` | 94 s |  |
| brownfield FRR policy, cosmetic | frr | **pass** | exit 0 | exit 0, `PASSED: 124 passed, 0 failed (124 checks)` | 63 s |  |
| 30-node multi-vendor lab, good (also angle 1's mixed lab) | mixed | **pass** | exit 0 | exit 0, `PASSED: 2027 passed, 0 failed (2027 checks)` | 526 s | deploy+boot 244 s, record 329 s, destroy 4 s, record exit 1 on 13 known gap(s) |
| 30-node multi-vendor lab, bad (also angle 1's mixed lab) | mixed | **pass** | exit 1 | exit 1, `FAILED: 1971 passed, 56 failed (2027 checks)` | 537 s |  |
| documented CI templates: YAML and actionlint | - | **pass** | every YAML block parses; every workflow lints clean | 16 workflows, 0 problem(s) | 0 s |  |
| every JSON report read against the published schema, status against exit code | - | **pass** | every report valid and consistent | 53 reports, exit 0 | 0 s |  |

## Angle 4: the AI agent

| Item | Driver | Result | Expected | Got | Time | Note |
|---|---|---|---|---|---|---|
| the MCP tools on a fresh lab, a leaky change rejected, result sizes | frr | **pass** | leaky change: DO NOT APPLY; fix: passed; record and verify answer | as expected | 535 s | tools/list 2988 tokens, dry_run 2575 tokens, start_run 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 50 tokens, get_result 1592 tokens, record_baseline 2097 tokens, verify_change 520 tokens; verify_change INCONCLUSIVE, known: M-8 (0.4.1): FRR 10.4.1 keeps a default-originate path stale after End-of-RIB; fail-safe INCONCLUSIVE, fix planned for 0.4.3 |

