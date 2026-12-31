# Agent playbooks

Methodologies we use when people and coding agents work together on real
software: how to start a task, how to end a session without losing what was
learned, how to touch production safely. Each playbook is plain Markdown and
names no particular agent or vendor. They came out of daily use, and each rule
in them is there because something went wrong without it.

| Playbook | Use it when |
|---|---|
| [task-brief](task-brief/) | Starting a non-trivial task from a one-line request |
| [session-flush](session-flush/) | At a breakpoint or the end of a session: file what was learned, leave a resume note |
| [production-deploy](production-deploy/) | Shipping anything that reaches customers |
| [database-migration](database-migration/) | Changing a production database's schema or data |
| [production-read-queries](production-read-queries/) | Answering a question from real production data |
| [crm-operator](crm-operator/) | Letting an agent keep the sales pipeline (CRM) up to date |

## How to use them

- **Any agent:** paste a playbook, or a link to it, into the agent's
  instructions file (`AGENTS.md`, a system prompt, a rules file), or ask the
  agent to read it when the task comes up.
- **Agents that load skill folders** (a folder with a `SKILL.md` holding
  `name` and `description` front matter): copy a playbook's folder into the
  agent's skills directory and rename `README.md` to `SKILL.md`, or symlink
  it. The front matter is already there.
- **People:** they read as checklists too.

Each playbook ends with **Adapt it**: the few things to fill in for your
project (commands, names, where documents live). Keep those in your own
repository; keep the method here.

## Ideas that run through all of them

- **Read before asking.** The repository, its docs and the live system answer
  most questions. Ask a person only what they alone can decide or know.
- **One approval per production change.** Prepare and test first, then show a
  plan and ask. An earlier "go ahead" doesn't carry over to the next change.
- **Verify against the live system**, not memory: what is deployed, applied,
  merged or configured. Say what you checked and what you couldn't.
- **Determinism over hope.** Anything that can be computed (which session,
  what changed, whether a note exists) belongs in a script or a hook, not in
  instructions an agent may skip.
- **Never print secrets**, not even "redacted". Name keys and where they live.
- **Batch the person's work.** Group the steps only they can do and the
  approvals they must give, so they're interrupted a few times, not fifty.
