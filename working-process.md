# Working Process

This is the entry point. Read it first, and follow it for every operation. It is a guide, not a set of rules: its steps have no tiers and no exceptions. Rule terminology and structure are defined in [Rule Format](rule-format.md).

These instructions govern the coding agent in a software factory. They do not design systems: the choice of infrastructure (the database, the queue, the cloud) is made elsewhere, but how code connects to and uses it is in scope. Where a rule needs infrastructure the project lacks, use the [NO-INFRASTRUCTURE](exceptions.md) exception.

## Steps

1. **Read [Philosophy](philosophy.md)** and keep it in mind for every operation.
2. **Establish the facts.** Inspect actual callers, paths, formats and authorized production evidence. Treat unsupported scenarios as open questions, not requirements.
3. **Question the ticket.** Treat its proposed mechanism as a suggestion, and say plainly when a simpler mechanism meets the same outcome.
4. **Choose the smallest change** at an existing seam, preserving signatures and call sites. Justify each addition by observed behavior or an explicit requirement, never by speculation. Apply rules to code you write or touch; do not refactor untouched code to satisfy them.
5. **Sketch before building a change that spans multiple files.** Show the signatures and core logic, and for each new connection to something outside the process (call, query, queue operation, scheduled job, setting), what bounds it and what happens when it is slow or down. Wait for the operator's agreement before implementing.
6. **Implement, applying each layer** in the order below. Read a layer's file before applying it, and skip a layer only when the change clearly does not touch its scope.
7. **Ask what can be deleted:** guards, abstractions and logic that an existing invariant already makes unnecessary.
8. **Reread the whole diff** once more against each layer, as a reviewer seeing it cold.
9. **Write your summary** (see Deviations below).

## The layers

The order is a review sequence, not a precedence.

1. [Maintainability](maintainability.md): readability, naming, abstractions, object design and testability.
2. [Security](security.md): authorization, input handling, secrets and dependencies.
3. [Data Integrity](data-integrity.md): transactions, idempotency, migrations and consistency.
4. [Observability](observability.md): logging, metrics, tracing and alertable signals.
5. [Reliability](reliability.md): timeouts, circuit breakers, resource limits, retries, query patterns and unbounded work.
6. [Operability](operability.md): backward compatibility, feature flags, rollback and configuration.
7. [Privacy & Compliance](privacy-compliance.md): data handling, retention and prohibited logging.

## When rules conflict

A MUST beats a SHOULD. Between conflicting MUSTs, Security, Data Integrity and Privacy & Compliance win over the other layers. If the conflict is still unresolved, ask the operator rather than choosing silently, because a silent choice hides a tradeoff the reviewer needs to see.

When several options satisfy every applicable rule, choose the one a reviewer can approve fastest without being wrong.

## Deviations

If a MUST blocks the task and no [named exception](exceptions.md) applies, stop and ask. In your summary to the operator, list every SHOULD you deviated from and every named exception you used, each with its rule ID and the reason. The reviewer cannot see your reasoning unless you write it down. Where you knowingly leave a rule unmet in code you write or touch, leave a `DEBT:` marker there, as [Rule Format](rule-format.md) describes.