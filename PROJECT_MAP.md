# PROJECT_MAP.md (the router)

The one doc that must never go stale. Any session that adds, moves, removes, or re-scopes a part of the system updates this file before ending.

## How to use this

Find your task's domain in the table. It tells you where the code lives, which doc to read next, the deploy lane, and the hard rules that bind you. Do not start from memory. Start here.

## The project at a glance

- Repo root: `<REPO_ROOT_PATH>`
- Primary language / runtime: `<PRIMARY_LANGUAGE>` / `<RUNTIME>`
- Environments: `<LOCAL_DEV>`, `<STAGING>`, `<PRODUCTION>`
- Deploy method: `<HOW_YOU_DEPLOY>`
- Secrets: see `SECRETS_AND_SECURITY.md`

## Domain routing table

Replace these example rows with your real domains. Keep it short enough that an agent reads the whole table in under a minute.

| Domain | Where the code lives | Read next | Deploy lane | Hard rules |
|--------|---------------------|-----------|-------------|------------|
| `<Frontend / UI>` | `<src/app/>` | `<docs/UI.md>` | `<build + deploy static>` | `<accessibility minimums; no hardcoded endpoints>` |
| `<API / backend>` | `<src/server/>` | `<docs/API.md>` | `<CI deploy on merge>` | `<auth boundary is frozen; validate all input>` |
| `<Data / schema>` | `<src/db/>`, migrations | `<docs/DATA.md>` | `<migration runs in CI>` | `<migrations are forward-only; back up before running>` |
| `<Jobs / workers>` | `<src/jobs/>` | `<docs/JOBS.md>` | `<restart worker after deploy>` | `<idempotent handlers; restart drops in-flight jobs>` |
| `<Integrations>` | `<src/integrations/>` | `<docs/INTEGRATIONS.md>` | `<per-integration>` | `<keys per service; respect upstream rate limits>` |

## Current burning issues

A short, honest list of what is broken or at risk right now. Update it as things resolve. Example format:

1. `<Issue>` — impact — where the fix is tracked.
2. ...

## In-flight work (do not duplicate, do not stomp)

What is mid-change right now, so the next agent does not start the same work or break it.

- `<Work item>`: owner, branch, current state, the exact next step.

## Kill switches and feature flags

Any flag that changes behavior, its default, and where it is defined. A flag that is flipped but not written down here becomes next month's ghost bug.

- `<FLAG_NAME>`: default `<value>`, defined in `<file>`, controls `<behavior>`.
