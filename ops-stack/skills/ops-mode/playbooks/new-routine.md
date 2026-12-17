### New routine

For adding a scheduled routine or splitting one in two.

1. **One job, one line.** What it does, when it stops, and what it never does.
2. **Name its state.** The files it reads and the files it writes. If another routine writes any of them, redesign so each file or column set has one writer.
3. **Place it on the clock.** It must not overlap a routine that reads what it writes. Give it a hard stop time.
4. **Design for a cut-off run.** Each step reads an "already done" marker before acting, so a rerun sends nothing twice.
5. **Write the prompt** from the local template if there is one. Sections: inputs and what to do when one is missing, steps, hard rules, the report. The scheduled task holds only a pointer to the file.
6. **Set the failure path.** If an input is unreachable: do nothing, tell the operator in one line, stop. Never ask a question and wait.
7. **Add verification** with `run-verification.md` before the first live run.
8. **First runs are supervised.** Start with sending off or a low cap. Raise it only after two verified runs, on the operator's yes.
9. **Add it to the local map.**

**Reply:** the job line, the state table with one writer per file, its slot on the clock, the prompt file path, the verification script, and the supervised-run plan.
