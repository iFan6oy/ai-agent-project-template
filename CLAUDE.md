# CLAUDE.md

Master context for AI agents working on `<PROJECT_NAME>`. Read this first, every session. It is the contract. If a doc under `docs/` contradicts this file, this file wins on behavior rules and the referenced doc wins on current facts. Fix whichever is wrong.

## What this project is

- **`<PROJECT_NAME>`**: `<ONE_LINE_DESCRIPTION>`.
- Primary language / runtime: `<PRIMARY_LANGUAGE>` / `<RUNTIME>`.
- Deploy target: `<DEPLOY_TARGET>`.
- Owner: `<OWNER_NAME_OR_TEAM>`.

## Boot sequence (in order, every session)

1. This file.
2. `PROJECT_MAP.md`: the router. It tells you where the code for your task lives and which doc to read next.
3. If your task touches a shared or in-flight area, read the latest `SESSION_HANDOFF_*` file so you do not stomp work already underway.
4. Pull before you edit. `git pull` at session start. Stale checkouts cause silent divergence.

## Model routing

Pick the tier for the job. Do not burn a heavy reasoning model on mechanical work, and do not use a cheap model to make architecture decisions.

- **Implementation tier** (default): code, refactors, bug fixes, styling, wiring, docs. If the architecture is already decided, use this.
- **Reasoning tier**: architecture, system design, tradeoffs, gnarly debugging, deciding what to build.
- **Creative tier**: genuinely novel product or UX ideas. Not routine coding.
- **Wide-context tier**: full-codebase reviews, multi-system audits, large refactor plans.

Fast test, in order: does it need the whole codebase in view (wide-context); are we deciding what or why (reasoning); does it need an idea nobody has had yet (creative); otherwise, implementation. Defaulting to the heavy tier for implementation is the most common and most expensive mistake.

## In-product model calls (if this project calls an LLM at runtime)

Cheap-first with escalation:
1. Try rules and heuristics with no LLM at all.
2. First LLM tier is the cheapest capable model.
3. Escalate to a stronger model only for the calls that need it.
4. Cache aggressively.
5. Each service reads its own keys from its own `.env`. Never harvest keys across services.

## Deploy discipline

- Deploy only what you authored or pulled and verified this session.
- Run the pre-deploy checks in `DEBUGGING_RUNBOOK.md` before every deploy. No exceptions.
- Bump version or cache identifiers together where the project uses them, so clients do not serve stale assets.
- After any deploy, record what shipped (see `SESSION_HANDOFF_TEMPLATE.md`).

## Do-not-touch list

Fill this with the parts of your system where a wrong move is expensive or irreversible. Examples of the kind of thing that belongs here:

1. Anything that moves real money or sends real messages to users. Human review before deploy.
2. Auth and permission boundaries. Never loosen them to make a feature work.
3. Frozen wire contracts shared across clients. Adding or renaming a field breaks other clients silently.
4. Any process that carries live state (a running stream, an in-flight job). Restarting it drops that state.
5. Force-killing the running app. Prefer a clean shutdown; abrupt kills can corrupt local state mid-write.

`<ADD YOUR PROJECT-SPECIFIC ENTRIES. Be specific: file, function, and why.>`

## Grounding rules (non-negotiable)

- Never fabricate data, counts, results, or test outcomes. No source for a number means omit it.
- "Done" means deployed and verified, not written. Say what you actually tested and on what surface.
- If a test fails, report the failure with the output. Do not paper over it.

## When uncertain

Two valid moves, in order:
1. Ask the owner. Direct question, your recommendation attached.
2. Write down what you know, what you are unsure of, and the exact next step in a `SESSION_HANDOFF` file, then stop.

Never guess on money flows, auth boundaries, anything on the do-not-touch list, deleting data, or restarting stateful services. "I was pretty sure" is how the expensive mistakes happen.
