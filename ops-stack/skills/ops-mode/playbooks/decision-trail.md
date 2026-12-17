### Decision trail

Adapted from pstack `show-me-your-work`. For a routine whose judgment calls the operator reviews later.

1. **Name the decisions worth a row.** Forks only: who was held for the operator and why, which offer was chosen, who was skipped, what was not sent. Not every action.
2. **Start the log** from `../references/decision-log-template.tsv`, one file per routine per month, in the routine's own folder. Columns: `ts`, `phase`, `decision`, `why`, `evidence`, `result`.
3. **Write rows in plain words.** Evidence is a pointer: a tracker ID, a message date, a file path. Never message text, and nothing a public reader could not see if the log leaked.
4. **Guard the cells.** No tabs or newlines inside a cell. Prefix a cell that starts with `=`, `+`, `-` or `@` with a single quote.
5. **Add the logging step through `prompt-change.md`.** One line in the routine prompt naming the log file and the decisions that get a row.
6. **Check it after the first real run:** rows exist, each has evidence, and the count matches the decisions in the run's report.

**Reply:** the decisions chosen, the log path, the prompt diff, and the first run that will write to it.
