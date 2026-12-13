---
name: deploying-and-smoke-testing
description: Use when shipping either site - aigeeksandfreaks or learnai. Covers the one-command deploy, the four guards, the migration, and the smoke test that has caught every real fault of the last day.
---

# Deploying, and proving it

There is **one command**, and it cannot do the two things that have hurt us:

```
bin/deploy.sh            # plan only — changes nothing
bin/deploy.sh --yes      # ship
```

## The guards, in order

| # | Guard | What it stops |
|---|---|---|
| 1 | **Clean tree, pushed work** | shipping a dirty directory, or unpushed work |
| 2 | **The migration gate** | a backend that exists locally and 404s in production |
| 3 | **The truth guard on the BUILT output** | shipping `1,284 shipped`, `2,140 builders`, `28m` |
| 4 | **The health check on the PUBLIC url** | a deploy that looks green and behaves dead |

**The truth guard greps `.next/standalone`, not the source.** A mock that
survived the build does not ship.

**The migration runs before the build, on the server.** A schema behind an app
is a 500 waiting to happen; a schema ahead of one is harmless for a moment.

## The smoke test

```
bin/smoke.sh                          # against the public URL
BASE=http://127.0.0.1:3000 bin/smoke.sh
```

**This is the script that finds the real faults.** It has caught, in one day:
dead `/tracks/<slug>` routes, a missing footer row, a `cp -r` that quietly
produced a server with no assets, and a page that called `notFound()` by design.
**None of those were findable by reading the code.**

It asks what a visitor's browser would expose:

1. do the doors open
2. do the **closed** doors stay closed (`/factory`, `/shipped` → 404)
3. **does any page still carry an invented figure**
4. does the API answer — which is how you know the schema is live
5. is the teaching order right, and is `hours` minutes again
6. does the footer have every row
7. **do accounts really work** — a real signup, and a short password refused
8. is the stylesheet 200

**Run it after every deploy, and run it locally before you push.**

## The faults of the day, so they are not repeated

| What | Why it happened |
|---|---|
| The CSS vanished | **a build overwrote the tree a running process was serving from.** Move the old build aside, build in the tree, keep the previous one for a rollback |
| A shipped fix was not live | **the release went to a directory systemd never pointed at.** The unit runs the tree — a step that produces no visible effect is a belief, not a step |
| Signup 404'd in production | **the migration was never run.** Guard 2 exists for this |
| Every deploy blocked | **`.env` and `db/custom.db` were tracked in git.** A database in git is a database you cannot delete; an `.env` in git is a secret waiting to be published |
| The standalone server served nothing | **`cp -r src dest` when `dest` does not exist copies src AS dest.** `mkdir -p` first, then copy into it |
| `PREV: unbound variable` and `mkdir: missing operand` | **a deploy script that was read but never run.** Three of these existed for hours before a run found them |

## The git laws

- **Stage named files. Never `git add -A`.** It has twice committed a nested
  `.yggdrasil` worktree into the tree — the exact wound `CRS-200` teaches.
- **Never merge without a human.** Push the branch, open the PR, stop.
- **A database file and an `.env` never go in the repository.** `.env.example`
  ships in their place.

## The order that works

```
branch → edit → lint · types · build → bin/smoke.sh locally → push → PR
      → merge (a human) → bin/deploy.sh --yes → bin/smoke.sh against the URL
```

**A step nobody has watched produce a real response is a belief.** Watch each one.
