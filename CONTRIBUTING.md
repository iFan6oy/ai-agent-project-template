# Contributing

This repo is worked by humans and AI agents. These rules keep them from stomping each other and keep the history clean.

## Before you start

1. Read `CLAUDE.md` (or `AGENTS.md` if you are a non-Claude agent). That is the contract.
2. `git pull` first. A stale checkout is the most common cause of a collision.
3. Check `PROJECT_MAP.md` for what is in-flight so you do not duplicate or break active work.

## Branches and commits

- Trivial patches can go to the main branch.
- Anything spanning multiple files or more than roughly 50 lines gets a branch (`<name>/feature-x`), a PR, and a review.
- Commit messages say what changed and why. The next contributor, human or agent, reads only your diff and your message. "tweaks" is not acceptable.

## Definition of done

- The pre-deploy checks in `DEBUGGING_RUNBOOK.md` pass.
- You verified the change on a real surface and can say what you tested.
- Any decision worth keeping is recorded (an ADR under `docs/adr/`, or a note in the project journal).
- No secret values in the diff. `.env.example` updated if you added a key name.

## For AI agents specifically

- Ground your claims. Do not report a result you cannot point to. "Done" means verified, not written.
- If you are uncertain about money flows, auth boundaries, data deletion, or anything on the do-not-touch list, ask or stop and write down the next step. Do not guess.
- End a session with in-flight work by filling out a `SESSION_HANDOFF` file.

## Reporting a security issue

Do not open a public issue for a vulnerability. Contact the owner directly at `<SECURITY_CONTACT>`. See `SECRETS_AND_SECURITY.md` for the project's posture.

## Code of conduct

Be direct, be kind, assume good faith. Disagree on the work, not the person.
