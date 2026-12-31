---
name: production-read-queries
description: Answer questions from real production data through a read-only path (a read-only role, a read-only transaction, an audited runner), never a writable connection. Use when a question about real customer or system state needs production data, before any production change, and to verify a deploy or migration.
---

# Read-only production queries

Agents are good at answering "what is actually in production?", and that is
worth having, as long as the path they use cannot write. The method makes
read-only a property of the plumbing, not of the agent's good behaviour.

## The read path

Give agents (and people) one command that runs a query in production and
prints the result, built so that writing is impossible:

- It connects as a **login that can only select**.
- It wraps every query in a **read-only transaction**.
- It runs **inside the production network** (a job or bastion), so no
  database address or password ever sits on a laptop or in an env file.
- It **records the query** in an audit log, so keep secrets out of the SQL.
- Old or frozen copies of the database **refuse to answer**, so nobody reads
  stale data by mistake.

## Rules

- **Read only.** A write (update, delete, backfill, manual migration) is a
  production change: propose the exact statement, run it only after the
  person approves that statement, and prefer a migration.
- **Never print a connection string** or any secret value.
- **Select only the columns you need, and add a limit.** Filter large tables
  by time and tenant.
- **Customer content is customer data.** Don't pull prompt text, documents or
  traces unless the question needs them, and never paste them into tickets,
  docs or outside tools.

## Useful starting points

Keep a short list of starter queries next to the runner: applied migrations,
a user and their organization, recent usage for one tenant, and how to list a
table's columns. Agents get to the answer faster from a known-good query.

## Adapt it

- The runner's name and what sign-in it needs.
- The read-only role and how its grants stay complete (ideally re-applied on
  every deploy).
- Your large tables, tenant column and time column.
- Which columns hold customer content.
