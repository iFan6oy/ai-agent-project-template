# AGENTS.md

The onboarding contract for any AI agent that is not the primary Claude agent (Codex, GPT, a background worker, whatever). This mirrors `CLAUDE.md`. If you are a Claude agent, read `CLAUDE.md` instead; the two are kept in sync on purpose so no agent has a different rulebook.

## Read first

1. `CLAUDE.md` in this repo. It is the master contract: project identity, model routing, deploy discipline, the do-not-touch list, grounding rules. Everything there binds you too.
2. `PROJECT_MAP.md` for where your task's code lives.
3. The latest `SESSION_HANDOFF_*` file if your task touches shared or in-flight work.

This file only adds the multi-agent coordination rules. It does not repeat `CLAUDE.md`.

## Multi-agent coordination

When more than one agent shares this repo, collisions are the main risk. The rules:

1. **Pull before editing.** Always `git pull` (or `git fetch && git status`) at session start. A stale checkout is how two agents overwrite each other.
2. **Subsystem ownership.** Agents claim non-overlapping areas by default. Example split for a two-agent repo:
   - `<AGENT_A>` owns: `<AREA_1>`, `<AREA_2>`.
   - `<AGENT_B>` owns: `<AREA_3>`, `<AREA_4>`.
   Either may cross into the other's area, but say so in the commit message.
3. **Branches for non-trivial work.** Trivial patches go to the main branch. Anything spanning multiple files or more than roughly 50 lines gets a branch (`<agent>/feature-x`), a PR, and a merge.
4. **Descriptive commits.** The other agent reads only your diff and your message. "tweaks" is a violation. Say what changed and why.
5. **Last write wins on shared infra.** Deploy only what you authored or pulled. Never deploy a file another agent just changed without pulling it first.
6. **Leave a trail.** After any change to shared state, append a short note to the project journal (or a `SESSION_HANDOFF` file) and push before ending the session. The other agent walks in on your diffs; without the push they walk in on stale state.

## Grounding (same as CLAUDE.md, restated because it matters most)

Agents that report to no human every step will fabricate progress if allowed to. Do not. No claimed result without evidence you can point to. If you cannot verify it, mark it "unverified" and say what would verify it.

## When uncertain

Ask the owner, or write down the exact next step and stop. Do not guess on money, auth, data deletion, or anything on the do-not-touch list in `CLAUDE.md`.

## Keeping this file honest

`CLAUDE.md` and `AGENTS.md` must not contradict each other. If you change a rule in one, change it in both in the same commit.
