# DEBUGGING_RUNBOOK.md

Symptom-first. Each entry: symptom, likely cause, how to diagnose, the fix, and what NOT to do. Add an entry every time you lose more than thirty minutes to something, so the next agent loses zero.

Line numbers and anchors drift. Grep for the thing, do not trust a remembered line number.

## Pre-deploy checks (run before EVERY deploy)

Fill these with the checks that catch your project's most common self-inflicted breakage. The rule is: the check runs before the deploy, every time, no exceptions.

```
<lint / typecheck command>
<test command>
<build command>
<any project-specific sanity check, for example a syntax scan of a bundled file>
```

If any check fails, fix it locally and re-run. Never deploy past a red check.

---

## Example entry format (replace with your real ones)

### 1. Clients serve stale assets after a deploy

Likely cause: a version or cache identifier was not bumped, so the client cache serves the old bundle.

Diagnose:
```
<command to compare the deployed version to the expected version>
```
Fix: bump the version identifier, redeploy, hard-refresh the client. Confirm the new version is served.
Do NOT: restart a stateful service to "clear the cache" if that service carries live state. That drops the state and does not fix caching.

### 2. A service is down

Diagnose, in order:
```
<how to check process status>
<how to read the last N lines of logs>
<how to check the port and the env file are present>
```
Common causes: a missing or empty env key, a port already held by a zombie process, an upstream rate limit. Fix the root cause from the logs, then restart once. Do NOT blind-restart in a loop; a high restart count is what "no diagnosis" looks like.

### 3. Secrets-related failure (auth 401, signature invalid)

Likely cause: a key is missing, expired, or was rotated in one place but not the clients that use it.
Diagnose: confirm the key exists in the environment (name only, never print the value) and matches across every consumer.
Fix: set or rotate the key in all consumers in the same change. See `SECRETS_AND_SECURITY.md`.
Do NOT: hardcode the key "temporarily" to unblock yourself. That is how keys end up in git history.

---

## Add your real entries below

Keep them ordered by how often they bite. The most common failure goes first.
