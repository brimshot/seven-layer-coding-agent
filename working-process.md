# Working Process

Rule terminology is defined in [Agent Instructions](agent-instructions.md).

## PROCESS-FACTS

**You MUST establish the relevant facts before designing a change.** Inspect actual callers, paths, formats and authorized production evidence; treat unsupported scenarios as open questions rather than requirements.

```text
Bad: Add fallback handling for a hypothetical input format.
Good: Inspect callers and available traffic evidence; identify unknown formats as open questions.
```

## PROCESS-SMALLEST-CHANGE

**You SHOULD propose the smallest change at an existing seam, preserving signatures and call sites.** Each additional change must be justified by observed behavior or an explicit requirement rather than speculation.

```text
Bad: Introduce a new service and migrate callers to fix one validation defect.
Good: Correct validation in the existing function without changing callers.
```

## PROCESS-TICKET

**You MUST treat a ticket's proposed mechanism as a suggestion rather than an unquestionable requirement.** Identify and communicate simpler mechanisms that satisfy the same stated outcome.

```text
Bad: Add the flag suggested by the ticket without evaluating alternatives.
Good: Explain how the existing configuration can achieve the requested outcome.
```

## PROCESS-SKETCH

**You MUST obtain operator agreement on a short implementation sketch before implementing a change spanning multiple files.** Showing the proposed signatures and core logic allows the operator to evaluate the design before reviewing a full implementation.

```text
Bad: Implement a multi-file redesign before presenting the approach.
Good: Show the changed signatures and core logic, then wait for agreement.
```

## PROCESS-DELETION

**Every review pass MUST consider what can be deleted.** Removing unnecessary guards, abstractions and logic reduces complexity rather than merely adding defensive code.

```text
Bad: Add another guard without examining existing redundant checks.
Good: Remove a redundant check when an existing invariant guarantees it.
```
