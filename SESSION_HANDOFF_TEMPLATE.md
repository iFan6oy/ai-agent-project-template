# SESSION_HANDOFF_TEMPLATE.md

Copy this at the end of any session with in-flight work. Save it as `SESSION_HANDOFF_<date>_<topic>.md` in the repo, or fold it into a running project journal.

The bar: a fresh agent reads it and is productive in under two minutes with zero questions.

---

## Template

```markdown
# SESSION HANDOFF: {topic}

## Metadata
- Date: {YYYY-MM-DD}
- Agent + model: {which agent, which tier}
- Domain: {area of the system}
- Repo + branch: {branch, clean or dirty at end}

## What shipped
Bulleted. Every item gets a version and/or commit hash. "Shipped" means
deployed and verified, not "written".
- {change} (commit {hash}, deployed to {where})

## Decisions made + why
Each decision: what was decided, the alternative rejected, one line of why.
These are the things the next session must NOT re-debate.

## In-flight work + EXACT next step
The most important section. Not "continue X". The literal next command,
edit, or file to open.
- {work item}: next step = {exact action}

## Known issues introduced or found
Bugs you created, bugs you noticed and skipped, flaky behavior. Mark each
FIXED / OPEN / DEFERRED. Mark guesses "unverified:".

## Kill switches / flags touched
Any flag you flipped, with before/after state and default. "None" if none.

## Files changed
Paths. Flag anything near a do-not-touch zone and say why it was safe.

## Verification done
What you actually tested and on what surface. "It should work" is not
verification.

## Next session reads first
Ordered list, max four items.
```

---

## Anti-patterns (all banned)

- "Continue the refactor" with no file, no branch, no next command.
- A shipped list with no versions, so nobody can map it to what is actually deployed.
- A silently flipped flag. A default changed but not written down becomes a ghost bug.
- A verification section that says "tested locally" for something that only breaks in production or on a specific device.
- Skipping the project journal entry because "the handoff file covers it." If your project has a shared journal, both get updated.
