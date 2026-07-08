# SECRETS_AND_SECURITY.md

Where secrets live (paths and key NAMES only, never values), the rules around them, and the rotation checklist. This file itself must never contain a secret value.

## Secret inventory

List every secret by location and key name. Values live only in the environment or a secret manager, never here and never in source.

| Location | Key names | Notes |
|----------|-----------|-------|
| `.env` (local, gitignored) | `<KEY_NAME_1>`, `<KEY_NAME_2>` | Local dev only. |
| `<secret manager / CI secrets>` | `<KEY_NAME_1>`, `<KEY_NAME_3>` | Production. |
| `<encrypted-at-rest file>` | n/a | Contains `<what>`, encrypted with `<key name>`. |

Add a row whenever you add a secret, in the same change.

## Rules (non-negotiable)

1. `.env` plus `.gitignore` from commit one on every project. Ship `.env.example` with key names and empty values.
2. Never hardcode a key in source. Not "temporarily." A temporary hardcode is a permanent git-history leak.
3. Never print a secret value into logs, commits, docs, chat transcripts, or error messages. Paths and names only.
4. Each service reads its own keys. Do not harvest a key from one service to use in another.
5. Secret files are readable only by the owner (mode 600 or the platform equivalent).
6. A new key or webhook gets added to the inventory above in the same session it is created.

## Encrypted-at-rest pattern (if you store a long-lived token)

If the project holds a long-lived third-party token (a bank link, an OAuth refresh token), encrypt it at rest rather than storing it plaintext:
- Store the token encrypted with a symmetric key.
- Store the encryption key separately from the ciphertext, with its own access control.
- The plaintext token never leaves the server and never reaches a client. Clients get only derived, scoped data.
- Gate the routes that use it behind the strictest auth the project has. Do not let a general-purpose bypass token open them.

## Pre-commit and pre-push scanning

Run a secret scanner before pushing, and ideally as a pre-commit hook:

```
gitleaks detect --source . --verbose
git log --all -S "sk-" --oneline    # also whsec_, AKIA, xoxb, ghp_, gsk_
```

Both should come back empty. If a secret was ever committed, rotating it is mandatory; removing it from history is not enough because it may already be cloned.

## Rotation checklist

Run this on a schedule (quarterly is a reasonable default) and immediately on any suspected leak.

Rotate:
- [ ] Any key that shows 401 or abuse in its provider dashboard.
- [ ] Any key or webhook URL that has appeared in a log or transcript.
- [ ] Shared bypass tokens, and every client that uses them, in the same hour.

Verify:
- [ ] All secret files have owner-only permissions.
- [ ] `gitleaks` on the full history is clean.
- [ ] Only the ports and services you can name are exposed to the internet.
- [ ] Backups exist, are recent, and at least one copy is off the primary machine.
- [ ] The strictest routes still reject a wrong or generic token (should be 401 or 403, never 200).
