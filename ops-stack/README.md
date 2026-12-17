# ops-stack

pstack's rigor, pointed at scheduled agent routines instead of code.

[pstack](../pstack) by Lauren Tan is built for software: git, pull requests, tests. ops-stack keeps its habits (find the root cause, prove it on the real artifact, turn repeated corrections into checks) and applies them to the things an unattended routine depends on: its prompt file, the scripts it calls, and the trackers it writes.

One rule is reversed. pstack tells the agent not to block on the human. In ops-stack every outside message, send cap, agreement and live task edit waits for the operator.

## Install

In Claude Code:

```
/plugin marketplace add Doug-Worksport/plugins
/plugin install ops-stack@cursor-plugins
```

pstack is optional. Install it alongside for the deeper versions of the skills the playbooks cite:

```
/plugin install pstack@cursor-plugins
```

## Use

Type `/ops-stack:ops-mode` and the task:

```
/ops-stack:ops-mode yesterday's afternoon run messaged someone twice. find out why.
/ops-stack:ops-mode change the follow-up prompt so second messages wait three days.
/ops-stack:ops-mode the sourcing prompt has grown. trim it.
```

It is for work on routines. Do not load it inside a routine run.

## Playbooks

| Playbook | For | pstack source |
|---|---|---|
| run postmortem | a run did something wrong | `reflect`, `correct` |
| prompt change | any edit to a routine prompt | `blast-radius`, eval playbook |
| prompt trim | a prompt file has grown | `no-prose` |
| run verification | proving a run did what it reported | `create-verification-skill` |
| decision trail | seeing why a run decided what it did | `show-me-your-work` |
| script fix | a bug in a script a routine calls | bug-fix playbook, `tdd` |
| new routine | adding or splitting a routine | none |

## Local map

ops-mode reads `OPS_MODE_LOCAL.md` from the root of your working folder: which routines exist, which prompt file each reads, who writes each tracker, and what checks already exist. A template is in `skills/ops-mode/references/local-map-template.md`.

Keep the filled copy private. This repository is public; names, paths, IDs and message text stay out of it.

## License

MIT. See `NOTICE.md` for what comes from pstack.
