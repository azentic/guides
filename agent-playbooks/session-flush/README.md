---
name: session-flush
description: File what a work session has learned since the last flush (done, decided, open, plus an honest retro on what cost time) into the right places after one approval, and leave a checked resume note so the session can be cleared and a fresh one can pick up with "resume". Use at a breakpoint (a shipped change, the end of a phase), before clearing or closing a session, and at the end of a long or eventful one.
---

# Session flush

Long agent sessions build up knowledge that lives only in the conversation:
why a decision was made, what is half-done, which command needed a retry,
what the person corrected. When the session is cleared or its context is
compacted, that knowledge is gone, and the next session re-discovers it the
slow way.

A flush is a save point. It covers only what is new since the last flush, so
it is cheap to run often. One pass does three jobs:

1. **File** what was done, decided and left open where the team will look.
2. **Look back** honestly: what cost time, and what to change.
3. **Make it safe to clear**: a resume note, plus a pointer that a fresh
   session finds without guessing.

Nothing is written until the person approves it.

## Split the work: script for facts, agent for judgment

Agents skip instructions, especially routine ones at the end of a long
session. So everything that can be computed goes in a small script, and the
agent only does what needs judgment.

| Piece | Done by | What it does |
|---|---|---|
| **digest** | script | Reads the session's log from the last flush mark onwards and writes a compact record: the person's messages (each with the reply it got), files changed, key commands (commits, PRs, deploys, production access), refused and failed tool calls, files edited three or more times, context compactions, and commits and PRs in that time range. Takes a session id or name, so an old session can be flushed from a new one. |
| **summary, retro, destinations** | agent | Reads the digest and the conversation, writes the flush, and proposes where each item goes. |
| **check** | script | Must pass before saying "safe to clear". It fails on: a resume pointer whose note doesn't exist, a note in a temporary folder, a broken index line, two pointers to one note, secret-looking values in notes, and no pointer for the current session. |
| **mark** | script | Records where this flush ended (log position, time, commit), so the next digest starts there. |
| **resume** | hook | When a session is cleared, the old session records its id, and the new session's start hook prints the matching resume notes into the new context. "Resume" then works without the agent remembering to look anything up. |

The digest's failure signals (refusals, errors, repeated edits) are facts. The
retro starts from them instead of from the agent's impression of how things
went.

## Steps

1. **Digest.** Run it and read the output alongside the conversation. After a
   compaction, the digest is the record. Commits in the time range may come
   from other sessions; keep only this session's.
2. **Check live state** for anything the resume note will state as fact
   (deployed, applied, merged, settings live), using the real system, not
   the conversation's memory of it. Mark what couldn't be checked.
3. **Write the flush**, short bullets, grouped by piece of work:
   - **Done:** what shipped or changed, with links, and how it was verified.
   - **Decided:** decisions, reasons, who decided.
   - **Open:** what's left and what each item waits on (a person, a vendor, a date).
   - **Gotchas and context:** surprises; facts the next session needs that
     the repository doesn't make obvious.
   - **Retro**, candid, with no flattery and no blame:
     - *Cost time:* the top few, each with a cause. Typical causes: a
       requirement that arrived late, an assumption not checked against the
       live system, a fix that needed a fix, a question the docs could have
       answered, approvals one at a time that could have been one plan,
       unrelated work mixed in.
     - *Agent could have:* concrete changes in how the agent worked.
     - *Person could have:* only what would really have helped (a fuller
       first brief, facts up front, sign-ins set up first, batched approvals,
       a separate session). If nothing, say so.

   Skip empty headings. A short delta gets a short flush.
4. **Propose destinations** in one numbered table (item, destination, why),
   retro changes included:
   - decisions → the feature's decision log;
   - status and what's left → its plan, or the ticket system;
   - what shipped and how it was verified → a progress log or README;
   - how a system works, and its gotchas → its README or spec;
   - a rule for anyone, any agent → one line plus its reason in the team's
     working rules (only if it's general and likely to recur; for a one-off,
     fix the code or docs instead);
   - the person's own style and preferences → the agent's personal memory;
   - nothing fits → leave it in the flush and say a home seems missing.

   Update a home that already holds an item instead of adding a second copy.
   Then ask once: "ok, ok except N, or change N to X?"
5. **Resume note and pointer** (part of the same approval), one per piece of
   work still in progress:
   - The *resume note*: for team work, a "Where we are" section in its plan;
     for side work, a note in a durable personal folder (never a temporary
     one). It holds the goal and constraints, the state as checked in step 2
     with the date, decisions or a link to them, open items and what each
     waits on, gotchas, and pointers (links, paths, the session log).
   - The *pointer*: one small entry per piece of work in the agent's personal
     memory, with two machine-readable lines:

         Session: <session id> (<session name>)
         Resume: <path to the note>#<section>   (or a ticket key or URL)

     plus one line in the memory index. Replace an existing pointer rather
     than adding a second; remove pointers for finished work (ask first).
6. **Apply what was approved.** Repository changes go in one reviewed change
   (pull request); ticket updates in the person's voice; memory directly.
   Never write secret values into notes or memory.
7. **Check.** Run it; fix and re-run until it passes.
8. **Mark.** Record the flush point and where things were filed.
9. **End** with what went where, in a few lines, and "safe to clear".

## Resuming

After a clear, the new session already has the resume context from the hook.
When the person types "resume": re-check the live state the next step depends
on, say in two lines where things stand, and continue. Mention other work in
progress in one line. If the cleared session was never flushed, offer to
flush it now by its id.

With no hook context (a brand-new session), run the script's resume command.
If no pointer matches, list the pointers one line each and ask which to pick
up.

## Adapt it

- **Session logs:** where your agent keeps its conversation log, and how to
  tell a person's message from a tool result in it. The digest is a parser
  for that format.
- **Session id:** how a command finds the current session (an environment
  variable, the hook's input), and which hooks your agent offers at session
  start and end.
- **Homes:** where your decision logs, plans, progress logs, specs and
  working rules live.
- **Memory:** where the agent's personal memory and its index live.
