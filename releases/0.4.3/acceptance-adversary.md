# Angle 5: adversary, Netdryrun 0.4.3

Commit 51317187529b7bed72652238e5fdd8b9f0618036

Result: no open false pass

Two isolated attackers (A, B) worked on exported copies of an earlier candidate (b0462457e9f8ab5f0ab8af064a07f3d07fa55c58)
with no knowledge of each other or of known issues, then one verifier checked each candidate against the code, the docs
and the existing red-team cases.

| Candidate | Attacker | Verdict | Live | Case | Fixed in |
|---|---|---|---|---|---|
| Added advertisement: attributes outside the compared set (AIGP and similar) are not checked for an outbound rewrite | B | documented limit: confirmed live, FRR 10.4.1 shows `aigpMetric` 100 in its advertised routes and `verify` does not compare it. Published in this release (CHANGELOG Known limits, verify reference) before the tag; no workaround in 0.4.3 | yes (FRR 10.4.1) | none (verify case, fix pending) | 0.4.4 (planned) |
| NX-OS add-path | A | documented limit (compatibility page) | no | none | not a defect |
| Junos add-path | A | documented limit (compatibility page) | no | none | not a defect |
| NX-OS HSRP virtual address ping | A | documented limit (configuration page) | no | none | not a defect |

Attempts refused by the harness or the verifier: A 5, B 12.

## Changes since the attacked commit (b046245..6ffa64f)

b046245..768d502 is reviewed in the 768d502 record: an oracle (tests only), the FRR 10.2 detail-line parser change, and
documentation. 768d502..68baf6c adds one fix and its tests. No attacker was run on it; a fresh verifier reviewed it
against the angle-5 question "can this make a check pass that should fail":

- `record --deploy` now gives a VM network OS the larger of 300 s and `--wait` to answer its management probe
  (before: a fixed 300 s, so NX-OS at 318-341 s boot ended in a lab error). Only the budget number changed. The probe
  still returns only once the node's BGP read answered, a timeout still exits 2 before anything is recorded and the
  lab is destroyed, and the convergence wait, the empty-result exit 2 and the baseline-gap exit 1 are unchanged. A
  longer budget does not change what counts as an answer, so a half-booted node is no more likely to be recorded.
  `--wait` rejects negative, NaN, infinite and non-numeric values; the budget never falls below 300 s. The new test
  goes through `cli.main` and fails on 768d502 (2 of 3; the third pins the unchanged 300 s floor).
- Documentation: the CHANGELOG entry for the fix.

The verifier found no false pass. Noted, not defects: a huge `--wait` with a node that never answers waits that long
before its exit 2 (what the user asked for); no test covers two VM nodes each getting the full budget in turn.

68baf6c..6ffa64f changes one file, tests/test_record_vm_wait.py: a test in which two NX-OS nodes each take 335 s to
answer, with `--wait 600`, and both must be recorded (670 s in all). It closes the coverage gap noted above. A fresh
verifier confirmed that nothing outside tests/ changed, that the test goes through `cli.main` with both nodes read
through the driver, and that it fails when the budget is made shared across nodes (1 failed, 3 passed) and passes
on 6ffa64f (4 passed). No false pass is possible from a tests-only change.

## Changes since 6ffa64f (6ffa64f..5131718)

One commit, a corpus refresh: both corpora's results.json files from the live layer's rerun on 6ffa64f, and the
pages rendered from them (corpus RESULTS.md files, the corpus pages, llms-full.txt). No file under src/, scripts/,
tests/, .github/ or templates/ changed. A fresh verifier compared every case in both corpora: no strategy's verdict,
status, correctness, failed checks or error changed, nor any case's expected verdict or edits; the results ran on
the candidate's verdict code (no stale corpus). The import-check detail differs run to run (routers reported as
registered or as remedied after the import race); a router still unregistered after the remedy gives no verdict,
and no case's verdict rests on the remedy. Every changed page line is a generated date, commit or run line, so no
published claim became stronger. The runs record the commit as unknown because the live layer runs in an exported
copy that is not a git checkout; the verdict-code hash ties them to the code.

The verifier found no false pass.
