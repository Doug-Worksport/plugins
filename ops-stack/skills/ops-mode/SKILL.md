---
name: ops-mode
description: Rigorous upkeep of scheduled agent routines (prompt files, the scripts they call, their trackers and run logs). Use for /ops-mode, or when asked to fix, change, trim, verify or review a routine after a run.
disable-model-invocation: true
---

# Ops mode

For the work around unattended routines: the prompt files they read, the scripts they call, and the state they write. It is not loaded inside a routine run. A run follows its own prompt file and nothing else.

Adapted from pstack. Where a playbook names a pstack skill, that skill is optional depth: if pstack is installed, read its `SKILL.md` and follow it; if not, the playbook stands alone.

## Local map

Read `OPS_MODE_LOCAL.md` at the root of the working folder before anything else. It names each routine, its prompt file, which runs share that file, its state files, its existing checks, and the approval gates. If the file is missing, build the map from the scheduled task list and the prompt files, show it, and offer to save it. Never guess a path.

The local map and the routine prompts are private. Nothing from them goes into this plugin or any public repository: no names, handles, IDs, paths, or message text.

## Non-negotiables

- First message: restate the goal and the smallest change that meets it, then proceed.
- **Approval gates outrank everything here.** A message to a person outside the team, a send cap, an agreement, a payment, a deletion, and any edit to a live scheduled task wait for the operator's yes. pstack's "never block on the human" covers only reversible edits to drafts and scripts.
- **One writer per file.** Check the local map for who writes a tracker or ledger before touching it. If a routine owns it, write a return or a proposal, not the file.
- **A routine may be running.** Check the schedule before editing a prompt file. Do not edit a file inside the window of a run that reads it.
- **Evidence from the run, not the summary.** A run's own report is a claim. Read the transcript, the tracker rows it wrote, and the sent items.
- **Structure before prose.** A rule a script can check becomes a check. Look for an existing linter or checker in the local map before writing a new one.
- Prose, your reply included, is plain and short. No jargon the operator would not use.

## Principles

The pstack principles that carry over to routines, restated:

- **Fix root causes.** Trace a bad send or a wrong row to the first step that went wrong. A guard added at the end is a fix only when the state it catches is legitimate.
- **Make operations idempotent.** A routine that is cut off and rerun must reach the same end state. No second copy of a message, no duplicate row. Find the "already done" marker each step reads before it acts.
- **Separate before serializing shared state.** Two routines writing one file is the bug. Give each its own file or its own columns before adding ordering rules.
- **Sequence verifiable units.** One change to one prompt, checked on one real run, before the next change.
- **Prove it works.** Done means the next real run did the right thing, read from its transcript and its writes.
- **Subtract before you add.** Delete the dead rule and the retired step before adding a new one. Prompt files only grow unless someone cuts.
- **Encode lessons in structure.** The second time the same correction is given, it becomes a script check, a tracker column, or a hard stop in the task wrapper.
- **Guard the context window.** Reading threads, transcripts and trackers goes to subagents. Keep conclusions in the main chat.

## Playbooks

Match the task to one playbook in `playbooks/` and copy its steps into the task list first.

| Playbook | For |
|---|---|
| `run-postmortem.md` | a run did something wrong, or the operator corrected its output |
| `prompt-change.md` | any edit to a routine prompt, above all one shared by two runs |
| `prompt-trim.md` | a prompt file has grown and rules contradict or repeat |
| `run-verification.md` | a routine has no scripted proof that a run did what it reported |
| `decision-trail.md` | the operator wants to see why a run decided what it did |
| `script-fix.md` | a bug or change in a script a routine calls |
| `new-routine.md` | adding a scheduled routine or splitting one in two |

No playbook fits: say so, write the steps you propose with a check after each, and wait for a yes.

## Reply

Lead with what changed or what was found, in the operator's words. Give each claim its evidence: the transcript line, the tracker row, the file and line. Label anything not checked as not checked. Close with the one decision that is the operator's, if there is one.
