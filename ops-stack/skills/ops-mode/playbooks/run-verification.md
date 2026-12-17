### Run verification

Adapted from pstack `create-verification-skill` and the prove-it-works principle. Goal: one script per routine that answers "did the last run do what it said?" from the real state.

1. **List the routine's claims.** What a run reports: messages sent, rows marked, files copied, items handed to the operator.
2. **Find the real artifact for each claim.** The sent folder, the tracker rows changed since the run started, the destination folder listing, the file hashes. Never the run's own summary.
3. **Write a read-only script** that takes a run date and prints, per claim, reported versus found. It writes nothing and sends nothing. Put it in the routine's own tools folder.
4. **Add the invariants** that hold after every run: no person messaged twice in the window, no row in two lanes, counts under the cap, no write after the stop time.
5. **Prove it.** Run it on a known good run (all pass) and on a known bad run or a doctored copy of the state (it must fail and name the row).
6. **Wire it in only with a yes.** Options: the operator runs it on demand; the routine runs it as its last step and reports the result; a later routine runs it on the earlier one.

**Reply:** the claims, the artifact behind each, the script path, its output on the good and bad run, and the wiring options.
