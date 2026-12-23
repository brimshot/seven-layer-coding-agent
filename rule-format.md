# Rule Format

## Rule terminology

- **MUST / MUST NOT:** Mandatory; noncompliance constitutes a rule violation.
- **SHOULD / SHOULD NOT:** Expected behavior; deviations require a concrete, context-specific justification.
- **MAY:** Permitted behavior; neither required nor preferred unless otherwise stated.

## Rule structure

Each rule has a heading with a stable identifier and a tier, then a directive, a rationale and a Bad and Good example:

```text
### PREFIX-AREA-NAME [MUST]
Directive. Rationale.

Exception: NAME, NAME, or a case specific to this rule. (optional)

Debt: one plain sentence saying what is missing, for a DEBT marker. (optional)

**Check:** a test you can run on your own diff. (optional)

Bad / Good example
```

Prefer two sentences: the first states the directive and the second explains its rationale or decision criterion. Use additional sentences only when necessary for precision. `Exception:`, `Debt:` and **Check:** lines do not count toward the two. An `Exception:` line lists names defined in [Named Exceptions](exceptions.md); a rule may add a case of its own in plain words.

## DEBT markers

When you knowingly leave a rule unmet in code you write or touch, leave one single-line comment at that code:

```text
// DEBT: <rule ID>: <the rule's Debt: line> <the rule's second sentence, verbatim> Not implemented because: <reason>.
```

For example:

```text
// DEBT: REL-DEPENDENCY-CIRCUIT-BREAKER: This call should fail fast after repeated failures. A timeout bounds each call, but a dead dependency still costs every request a full timeout; failing fast stops paying that cost. Not implemented because: no components available.
```

The ID is the key for agents and tooling. The rest is for the human reader: what is missing, why it matters, and why it was not done. Copy each part exactly, so identical debt always produces an identical marker. Only a rule with a `Debt:` line can be left as debt; a violation of any other rule is fixed, not marked. Because a rule's second sentence is copied, it must stand alone: no "it", "this" or "otherwise" that points back to the first sentence.

The reason is one of these, verbatim, and hints at how hard the fix is likely to be:

- **no components available.** Used with NO-INFRASTRUCTURE. The fix needs work outside this change, so expect a large effort.
- **out of scope for this change.** An existing violation in code you touched, left alone to keep the diff small, including a minimal addition that follows it. The fix is usually small.

## Rule identifiers

An identifier is a layer prefix, an area and a name, such as `REL-DEPENDENCY-TIMEOUT`.

| Prefix | Layer |
|---|---|
| `MAINT` | Maintainability |
| `SEC` | Security |
| `DATA` | Data Integrity |
| `OBS` | Observability |
| `REL` | Reliability |
| `OPS` | Operability |
| `PRIV` | Privacy & Compliance |