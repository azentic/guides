---
name: crm-operator
description: Let an agent keep the sales pipeline in a CRM up to date (accounts, contacts, opportunities, stages, current status, activities, documents) through the CRM's command-line tool or API, following fixed conventions, and regenerate a read-only snapshot for the team. Use when asked to add or update prospects, deals, partners or activities.
---

# CRM operator

A small team rarely keeps its CRM current by hand. An alternative: the agent
is the only data-entry path. People say what happened ("demo went well,
they want a pilot"), the agent updates the CRM following written
conventions, and the team reads a generated snapshot instead of the CRM's
screens. The conventions are what make that work: without them, every update
is a judgment call and the data drifts.

## Setup

- The CRM's command-line tool or API, signed in to your org under a fixed
  alias, with a command that confirms the connection.
- A snapshot generator: a script that queries the CRM and writes one
  self-contained, read-only page (data baked in, nothing to run) that the
  team opens.

## Conventions to write down

Decide these once and keep them in the playbook, so every update is
mechanical:

- **Names:** an opportunity naming pattern (for example `<Company> - <Product>`).
- **Defaults:** the close date when none is known; when to set an amount.
- **Stages, in order,** with a one-line definition each, read live from the
  CRM rather than remembered. Draw the line where people confuse stages; a
  common one is *pilot-contract negotiation* (part of the pilot stage) versus
  *commercial negotiation* (its own stage). A finished free pilot isn't a
  win; a signed paid contract is.
- **People:** required fields; role in the title; free-form notes (champion,
  referral, profile link) in the description.
- **No duplicates:** search before creating; update the existing record.
- **What gets an opportunity:** a real deal does; investors and advisors get
  an account and contact only; partners are marked as partners on the
  account, with no opportunity.
- **Third parties on a deal** (agencies, resellers): contacts on the
  customer's account with their affiliation noted, not a separate account,
  unless they're a recurring partner.

## Current status

Keep one short, current line per deal in a standard field (a "next step"
field), and per partner in the account description. Longer history goes in
logged activities, not in that line. The snapshot shows the status line on
each card.

## Day-to-day

- **Log real interactions** (emails, calls, notes) as activity records, so
  the history survives on the record.
- **Ground updates in the latest email thread** when email is synced into the
  CRM; read it before writing a status.
- **Attach documents** (proposals, signed contracts) to the opportunity with
  clear titles; delete superseded versions.
- **Writes with tricky characters** (apostrophes, newlines, `$`): use the
  API with a JSON body instead of the command line's quoting.
- **Regenerate the snapshot after every change.**

## Safety

- Confirm before deleting records or changing stages in bulk.
- Treat contact details as personal data: don't paste them outside the CRM
  and the team's snapshot.
- Adding team members to the CRM costs licences; check before provisioning.

## Adapt it

- Your CRM, its tool, and the org alias.
- Your naming pattern, stage list and definitions, and status fields.
- Where the snapshot generator lives and how the team opens the page.
