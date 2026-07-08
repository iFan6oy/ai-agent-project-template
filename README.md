# ai-agent-project-template

A working agreement for projects built with AI coding agents (Claude Code, Codex, GPT, and friends).

Multiple agents, or one agent across many sessions, tend to fail the same three ways: they collide on shared files, they claim progress that never happened, and they leak secrets into commits. This template is the set of docs that prevent all three. It is the genericized version of a system used across a 50+ project solo estate.

Click **Use this template**, fill in the placeholders, and your agents boot with rules instead of vibes.

## What you get

| File | What it does |
|------|--------------|
| `CLAUDE.md` | The master contract every agent reads first: who the project is, model routing, deploy discipline, the do-not-touch list. |
| `AGENTS.md` | The mirror for non-Claude agents (Codex, GPT). Points at `CLAUDE.md`, adds coordination rules for multi-agent repos. |
| `PROJECT_MAP.md` | The router. Given a task, it tells the agent where the code lives, which doc to read next, and which deploy lane to use. |
| `ROADMAP_7_DAY.md` | A weekly plan template. Keeps agents shipping toward a goal instead of polishing forever. |
| `DEBUGGING_RUNBOOK.md` | Symptom-first fixes. Turns "it broke" into a diagnosis in minutes. |
| `SESSION_HANDOFF_TEMPLATE.md` | How a session ends so the next one is productive in under two minutes. |
| `SECRETS_AND_SECURITY.md` | Where secrets live, the non-negotiable rules, and a rotation checklist. |
| `CONTRIBUTING.md` | How humans and agents share the repo without stomping each other. |
| `docs/adr/0001-example.md` | An Architecture Decision Record stub, so decisions get recorded once and stop getting re-litigated. |
| `.env.example` / `.gitignore` | Secrets hygiene from commit one. |
| `PRE_PUBLISH_CHECKLIST.md` | Run before any repo goes public. |

## How to use it

1. Click **Use this template** (or clone and re-init the git history).
2. Search the repo for `<PLACEHOLDER>` style tokens and replace them. The main ones:
   - `<PROJECT_NAME>`, `<ONE_LINE_DESCRIPTION>`
   - `<PRIMARY_LANGUAGE>`, `<RUNTIME>`, `<DEPLOY_TARGET>`
   - `<AGENT_A>` / `<AGENT_B>` (for multi-agent repos, for example Claude and Codex)
3. Fill `PROJECT_MAP.md` with your real domains as you build them. This is the one file that must never go stale.
4. Commit `.env.example`, never `.env`. Confirm `.gitignore` covers your secret files before the first push.
5. End every meaningful session with a `SESSION_HANDOFF` entry.

## The philosophy in four lines

- **Ground everything.** No claimed result without evidence. An agent that cannot cite it did not do it.
- **Write the decision down once.** Then reference the doc instead of re-deciding.
- **Secrets never touch source.** `.env` plus `.gitignore` on day one, every time.
- **A stale state file is worse than none.** If a handoff or map is out of date, fix it or delete it.

## License

MIT. See `LICENSE`. Use it, fork it, adapt it. Attribution appreciated, not required.
