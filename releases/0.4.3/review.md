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
