### Prompt trim

Adapted from pstack `no-prose`. Scope is the file or files the operator names.

1. **Measure.** Lines and bytes per file before any edit.
2. **Classify each rule,** not each file:
   - *dead*: names a retired step, file or task
   - *duplicate*: said elsewhere in the same file or in a file that overrides this one
   - *checkable*: a cap, a stop time, a "never twice", a required file, a column format
   - *judgment*: tone, who gets which offer, when to hand to the operator
3. **Delete dead and duplicate rules.** Keep the copy in the file that wins.
4. **Move checkable rules into checks**, one at a time. Extend an existing script from the local map before writing a new one. Show each check failing on a real past violation, then delete the prose it replaces. Never leave both.
5. **Never delete a safety, send-limit or approval rule on the promise of a check that does not exist yet.** It stays until the check runs and passes.
6. **Leave judgment rules** but shorten them: the rule, then one real example.
7. **Measure again** and hand the result to `prompt-change.md` for the diff, dry read and approval.

**Reply:** before and after sizes, a table of each rule moved with the check that now enforces it, what was deleted and why, and what stayed as prose.
