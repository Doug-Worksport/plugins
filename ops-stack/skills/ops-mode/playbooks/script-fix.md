### Script fix

Adapted from pstack's bug-fix playbook and `tdd`. For a script a routine calls.

1. **Reproduce first.** Run the script on a copy of the real input that shows the fault. Never on the live tracker or ledger.
2. **Write the failing check** if there is a cheap way: a small input file and the expected output.
3. **Find the root cause** and fix it there. Keep the change small.
4. **Rerun** the failing case and one normal case. Paste both results.
5. **Check idempotence.** Run it twice on the same input; the second run changes nothing.
6. **Check the callers.** From the local map, every routine prompt that calls this script and the exact arguments it passes. A changed flag or output format goes through `prompt-change.md`.
7. **Leave the copy and test files out of the working folder** when done.

**Reply:** the fault, the cause with file and line, the fix, the before and after output, the idempotence result, and the callers checked.
