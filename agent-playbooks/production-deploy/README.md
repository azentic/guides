---
name: production-deploy
description: Ship a change to production (services, database migrations, web app, client releases) through one deploy script, with a reviewed plan, a per-deploy approval, and verification from outside. Use when asked to build, deploy, ship, release, roll out or roll back anything customers use.
---

# Production deploy

Every deploy reaches customers. The method puts one script between the agent
and production, so the steps are the same whoever (or whatever) types the
command, and the approval is about a concrete plan rather than a vague "go
ahead".

## The deploy script

Have one entry point with four kinds of command:

- **doctor:** lists missing tools and sign-ins, and how to fix each.
- **plan [target]:** prints what would ship without changing anything: the
  commit, which services changed, pending migrations, which tests will run,
  and warnings (not on the main branch, infrastructure files changed, a
  migration nobody expected).
- **deploy [target] --yes:** deploys a *pushed* commit from a clean checkout
  (uncommitted edits never ship). It runs the tests, deploys, then verifies:
  health checks, that the served version is the commit just deployed, which
  migrations were applied, and that the web bundle is the new one.
- **rollback [tag] --yes:** returns to a known earlier release.

The script is the source of truth for how to deploy. Agents and people both
call it; nobody runs the underlying cloud commands by hand.

## Steps

1. **Doctor** if tools or sign-ins might be missing. Ask the person to sign
   in where needed; don't work around a missing credential.
2. **Commit and push** the change.
3. **Plan**, and show the person the plan: commit, services, migrations,
   tests, warnings.
4. **Ask before deploying**, naming what will ship, even if they asked for
   "a deploy" earlier. One approval covers one deploy.
5. **Deploy**, and report the script's result. If a check fails, say so with
   the output; don't retry blindly.
6. **Rollback** needs the same ask.
7. **Record it:** a dated entry in the progress log saying what shipped
   (commit, services, version), how it was verified, and what is still
   unverified.

## Rules

- No production deploy, manual migration or infrastructure apply without a
  go-ahead for that specific action. Make the agent's permission settings
  ask for these commands rather than allow them.
- Never print environment-file or secret values.
- Skip tests only when the person explicitly asks.
- Retired deploy paths stay retired: remove them from docs, and say so in the
  agent's instructions, so nobody deploys the old way out of habit.

## Adapt it

- The script's name, targets and service names.
- Which commands your agent's permission settings should always ask about.
- Where the progress log lives.
