---
name: task-brief
description: Turn a one-line request into an agreed brief (outcome, constraints, assumptions, steps only the person can do, check-ins) by reading the project first and asking only the few questions that matter, then do the work to that brief. Use at the start of any non-trivial task (a new service, an infrastructure change, a multi-step feature, incident work).
---

# Task brief

The person knows the outcome they want, not every detail. The agent's job is
to fill in the details from the project, ask only what it can't find, and
agree on when it will stop and check in. Then it works with as few
interruptions as that brief allows.

The failure this prevents: building for an hour on an assumption the person
would have corrected in five seconds, or interrupting them fifty times for
things the repository already answered.

## Empty or unclear request

If there is no request, or too little to tell what the task is ("fix it" with
nothing to say what "it" is), don't guess and don't start. Explain the usage
in a few lines, with two or three example one-liners, and stop.

A request that names the task but leaves big gaps is normal: fill the gaps
with the steps below.

## Steps

1. **Read before asking.** The team's working rules, the project's agent
   instructions, the docs and code for the area (READMEs, requirements,
   plans, specs), the ticket if one is named, and any notes from earlier
   sessions. Anything those answer is not a question.
2. **Ask 3-5 questions at most**, in one message, each with a recommended
   answer, so the person can reply "yes" or correct one. Ask only what
   changes the work:
   - who it's for, and where the scope ends;
   - what must not change;
   - decisions only they can make (cost, access, policy);
   - facts only they have (who is legitimate, what was already done by hand).
3. **Write the brief**, short:
   - **Outcome:** what is true when it's done, and how that will be checked.
   - **Constraints:** the working rules that matter most here, plus theirs.
   - **Assumptions:** what you decided without asking. They correct these
     now, not after you've built on them.
   - **Needs the person:** steps only they can do (DNS, console actions,
     sign-ins, sending mail, approvals), batched and timed.
   - **Check-ins:** usually 2-4 (plan approval, one batch of production
     approvals, a hands-on test, a decision). Say what you'll do on your own
     between them.
4. **On "go", work to the brief.** Test before asking anyone to look. Batch
   approvals into named, reviewed plans instead of one prompt per command.
   Come back early only for a surprise that changes the outcome, cost or
   safety; note smaller surprises and report them at the next check-in.
5. **Keep the brief current.** If the scope changes, restate the brief in two
   lines, so later work (and the session's retro) can compare against it.

## Rules

- Per-action approval rules (production writes, deploys, infrastructure
  applies) still hold. A check-in groups them into one reviewed plan; it
  doesn't skip them.
- Don't turn the questions into a form. If the request is already clear,
  write the brief with zero questions and ask for "go".

## Adapt it

- Where your working rules and agent instructions live.
- Where requirements, plans and specs live, and your ticket system.
- Which actions in your project always need a per-action approval.
