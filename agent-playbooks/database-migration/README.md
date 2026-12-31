---
name: database-migration
description: Write, test and ship a database migration (schema change, backfill, one-off data fix) safely on a shared production database. Use when a change needs a new table, column, function, trigger or access policy, or a data change in production.
---

# Database migration

In a shared, multi-tenant database, a bad migration hurts every customer at
once. The method: one numbered file per change, tested on a throwaway copy of
the exact production database version, applied by the deploy pipeline, never
by hand.

## Write it

1. **Number it from the main branch**, not just yours (fetch first). Two
   branches that both take the next number collide at deploy time.
2. **Start the file with a comment** saying what it changes and why. Run each
   file in one transaction, so it applies fully or not at all.
3. **Make it safe on live data:** additive where possible (add, don't
   rename); idempotent guards (`if not exists`, `on conflict do nothing`)
   where they fit; no long locks on the largest tables.
4. **Replacing a function or trigger:** copy the current body from the newest
   migration that defines it, and check with a read-only query that
   production matches it before changing it. Otherwise you can silently
   revert someone else's fix.
5. **New tables get the same access rules as their neighbours** (row-level
   security, read-only role grants). Better still, grant read-only access in
   a script that runs after every deploy, so no migration can forget it.

## Test it

- On a **throwaway database of the same major version as production**,
  never a shared one. Versions differ in small ways that break deploys (a
  word reserved in one version and not in another).
- To test a backfill: apply every migration *before* yours, insert the data
  yours should change, run the real migration runner, check the result.
- Then run the application's database tests against it.

## Ship it

- Through the normal deploy (see `production-deploy`). The pipeline applies
  pending migrations inside the production network before any service rolls
  out.
- Before deploying, check with a read-only query which migrations production
  has applied, so no other pending migration you don't expect rides along.
- Never run the migration runner against production yourself unless the
  person asks for that specific run. It applies every pending file, not just
  yours.
- Afterwards, confirm the effect with a read-only query and record it in the
  progress log.

## Adapt it

- Where migrations live, their naming, and the runner.
- Production's database version, and how to start a throwaway one locally.
- Your access-control conventions for new tables.
