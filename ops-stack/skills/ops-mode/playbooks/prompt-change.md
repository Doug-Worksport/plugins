### Prompt change

Adapted from pstack `blast-radius` and the eval playbook. A prompt file is code that runs unattended; a small edit can change what every run that reads it sends.

1. **List every reader.** From the local map: each scheduled task and each other prompt that reads this file or is overridden by it. A file shared by a morning and an afternoon run has two readers.
2. **Check the clock.** If a reader runs within the next hour, or is running now, stop and say when it is safe.
3. **State the one fact the change is safe because of.** Example: "this section is read only by the afternoon run". Prove it by reading the file's section markers and each reader's wrapper, not by assuming.
4. **Look where a text search stops:** a rulebook that "wins where it is newer", step numbers another file cites, a column name a script parses, a marker string a later step looks for.
5. **Make the smallest edit.** Delete what it replaces in the same edit. Update the version line and date at the top of the file if it has one.
6. **Run the existing prompt checker** named in the local map. Fix what it reports.
7. **Dry read.** In a subagent with no other context, give it the edited file and one real case from a recent run, and ask what it would do. Compare with what should happen. For a risky change, run the old and new file on the same three cases and compare blind.
8. **Show the diff and wait.** The operator approves before a live routine reads the new file.
9. **Verify on the next real run** of each reader. Read its transcript for the changed step. Until then the change is "not verified".

**Reply:** the readers, the safety fact and its proof, the diff, the checker result, the dry-read result, and which reader's next run will confirm it.
