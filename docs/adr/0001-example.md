# ADR 0001: Record architecture decisions

- Status: Accepted
- Date: 2026-01-01
- Deciders: `<who decided>`

## Context

Decisions get made, then forgotten, then re-litigated three sessions later by an agent who was not there the first time. An Architecture Decision Record (ADR) captures a decision once so it stops costing time.

This is the example ADR. Copy it to `000N-<slug>.md` for each real decision. Keep them short.

## Decision

We record every non-trivial architecture or process decision as an ADR in `docs/adr/`. Each ADR states the context, the decision, the alternatives rejected, and the consequences. ADRs are append-only: to reverse a decision, write a new ADR that supersedes the old one rather than editing history.

## Alternatives considered

- **No ADRs, rely on memory and chat history.** Rejected: chat history is not searchable by the next agent, and memory does not survive a session boundary.
- **A single running decisions doc.** Rejected: it grows unbounded and nobody can tell which decisions are still current.

## Consequences

- Every settled decision has one canonical location.
- An agent can read the ADR folder and understand why the system is shaped the way it is.
- "We already decided this, see ADR 000N" ends the re-debate in one line.
