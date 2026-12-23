# Rule Enforcement Sort (working analysis)

Each category has two sections:

- **Mechanical:** a script, linter, scanner, type checker or test can verify it without judgment. A rule appears here when only a slice of it is checkable, and the slice is described.
- **Judgment:** an agent or reviewer must decide. A rule appears here for whatever part a tool cannot check.

A rule that has both a mechanical slice and a judgment part appears in both sections. A check verifies form, not intent: a mechanical pass shows a timeout exists, not that its value is sensible.

Tool choice varies by language, so the actual checks belong in the language extensions, not in the core rules.

---

# Maintainability

## Naming

### Mechanical
- `MAINT-NAMING-GRAMMAR`: booleans whose names lack a predicate form (`is`, `has`, `should`…). Needs type information.

### Judgment
- `MAINT-NAMING-CONTEXT`
- `MAINT-NAMING-GRAMMAR`: the non-boolean half (does a noun name the value it holds).
- `MAINT-NAMING-LIMITS`
- `MAINT-NAMING-QUALIFICATION`
- `MAINT-NAMING-DISTINCTION`
- `MAINT-NAMING-REASONS`

## Functions

### Mechanical
- `MAINT-FUNC-PURITY`: assignments to members outside the constructor.
- `MAINT-FUNC-INDIRECTION`: one-line delegating functions with a single caller.
- `MAINT-FUNC-OUTCOME`: names containing `Legacy`, `V2` or `UsingX`; boolean flag parameters.
- `MAINT-FUNC-QUERIES`: methods named `Is`, `Should`, `Try` or `Get` that assign to members.
- `MAINT-FUNC-PARAMETERS`: unused parameters.

### Judgment
- `MAINT-FUNC-PURITY`: whether a member is truly a dependency, and whether a method's inputs are all in its signature.
- `MAINT-FUNC-INDIRECTION`: whether the name says more than the body.
- `MAINT-FUNC-OUTCOME`: whether a caller is choosing the mechanism.
- `MAINT-FUNC-QUERIES`: state changes beyond member assignment (I/O, calls to other mutators).
- `MAINT-FUNC-PARAMETERS`: parameters used only to be relayed.

## Control flow

### Mechanical
- `MAINT-FLOW-POSITIVE`: a narrow slice only, such as negated conditions on an if/else.

### Judgment
- `MAINT-FLOW-POSITIVE`: whether a condition makes the reader negate.
- `MAINT-FLOW-GUARDS`

## Error handling

### Mechanical
- `MAINT-ERROR-HANDLING`: catch clauses that list several specific exception types from deeper layers.

### Judgment
- `MAINT-ERROR-HANDLING`: whether the chosen exception type matches what the caller will do with the failure.

## Objects

### Mechanical
- `MAINT-OBJECT-INVARIANTS`: setter methods, `init`-style methods, public non-readonly properties, null checks on members inside methods.
- `MAINT-OBJECT-ENCAPSULATION`: public non-readonly properties.
- `MAINT-OBJECT-SIGNATURES`: missing visibility or return types.

### Judgment
- `MAINT-OBJECT-INVARIANTS`: whether the constructor refuses broken input, and whether a call sequence can still go wrong.
- `MAINT-OBJECT-ENCAPSULATION`: whether behavior, not data, is what the class exposes.

## Temporal coupling

### Mechanical
- `MAINT-TEMPORAL-HIDDEN-STEPS`: comments or docblocks containing "must call", "remember to", "before calling".
- `MAINT-TEMPORAL-FLUENT`: a terminal `build()` or `finish()` on a chain.
- `MAINT-TEMPORAL-INITIALIZATION`: methods named `init`, `setup` or `load`.
- `MAINT-TEMPORAL-PAIRED-CALLS`: open/close, lock/unlock and begin/commit pairs outside a wrapper, where a resource-leak lint exists.

### Judgment
- `MAINT-TEMPORAL-HIDDEN-STEPS`: hidden steps nobody wrote down.
- `MAINT-TEMPORAL-ORDER`
- `MAINT-TEMPORAL-FLUENT`: whether every call leaves the object complete.
- `MAINT-TEMPORAL-INITIALIZATION`: half-built objects under other names (`prepare`, `open`).
- `MAINT-TEMPORAL-PAIRED-CALLS`: recognizing paired calls in custom APIs.

## Comments

### Mechanical
- `MAINT-COMMENT-PURPOSE`: ticket-number patterns inside comments.
- `MAINT-COMMENT-LENGTH`: sentence count of a comment (exempting DEBT markers).

### Judgment
- `MAINT-COMMENT-PURPOSE`: whether a comment says why, and whether a rename would remove it.

---

# Security

## Authorization

### Mechanical
- `SEC-AUTHZ-DEFAULT-DENY`: a route-coverage test that every entry point has an authorization check.
- `SEC-AUTHZ-OBJECT-LEVEL`: a test that requests another caller's object and expects denial.
- `SEC-AUTHZ-SERVER-TRUTH`: reads of role or identity fields from request bodies or parameters.

### Judgment
- `SEC-AUTHZ-DEFAULT-DENY`: whether the rule granting access is the right one.
- `SEC-AUTHZ-OBJECT-LEVEL`: which objects need ownership checks.
- `SEC-AUTHZ-SERVER-TRUTH`: which request fields carry identity.

## Input handling

### Mechanical
- `SEC-INPUT-INJECTION`: static analysis for concatenation into query or command APIs.
- `SEC-INPUT-OUTPUT-ENCODING`: unescaped output sinks flagged by static analysis or template lint.
- `SEC-INPUT-PATHS`: file operations on request-derived paths.
- `SEC-INPUT-OUTBOUND-URLS`: HTTP client calls on request-derived URLs.
- `SEC-INPUT-DESERIALIZATION`: banned unsafe deserializers.

### Judgment
- `SEC-INPUT-INJECTION`: interpreters the tools do not know (custom templating, shell wrappers).
- `SEC-INPUT-OUTPUT-ENCODING`: which context a value lands in.
- `SEC-INPUT-VALIDATION`
- `SEC-INPUT-PATHS`: whether the confinement check is sufficient.
- `SEC-INPUT-OUTBOUND-URLS`: whether the allowlist is adequate.
- `SEC-INPUT-DESERIALIZATION`: whether the parsed shape is validated.

## Secrets

### Mechanical
- `SEC-SECRET-NO-HARDCODE`: secret scanners.
- `SEC-SECRET-NO-LEAK`: log calls that include variables named `password`, `token` or `secret`.

### Judgment
- `SEC-SECRET-NO-LEAK`: whole request, header or config objects reaching a log or an error.

## Cryptography

### Mechanical
- `SEC-CRYPTO-VETTED`: banned hash functions for passwords, imports of hand-rolled crypto.
- `SEC-CRYPTO-RANDOMNESS`: non-cryptographic random calls flagged by security linters.

### Judgment
- `SEC-CRYPTO-VETTED`: whether an operation is security-relevant at all.
- `SEC-CRYPTO-RANDOMNESS`: which values must be unguessable.

## Dependencies

### Mechanical
- `SEC-DEPENDENCY-ADD`: the package exists in the registry, and its age and maintenance signals.
- `SEC-DEPENDENCY-PINNED`: lockfile present, no `latest` or open ranges.

### Judgment
- `SEC-DEPENDENCY-ADD`: whether the dependency is needed, and whether an existing one would do.

## Configuration

### Mechanical
- `SEC-CONFIG-SECURE-DEFAULTS`: configuration scanners that flag debug or permissive defaults.

### Judgment
- `SEC-CONFIG-SECURE-DEFAULTS`: whether a new setting's default is the safe one.

## Error handling

### Mechanical
- `SEC-ERROR-DISCLOSURE`: a test comparing the response (body, status, timing bounds) for two failure states.
- `SEC-ERROR-FAIL-CLOSED`: a test that makes the check throw and asserts denial.

### Judgment
- `SEC-ERROR-DISCLOSURE`: which differences leak information.
- `SEC-ERROR-FAIL-CLOSED`: which code paths count as security checks.

---

# Reliability

## Dependencies

### Mechanical
- `REL-DEPENDENCY-TIMEOUT`: outbound client calls with no timeout.
- `REL-DEPENDENCY-CIRCUIT-BREAKER`: direct use of a client outside the project's shared wrapper.

### Judgment
- `REL-DEPENDENCY-TIMEOUT`: whether the value is sensible for the call.
- `REL-DEPENDENCY-CIRCUIT-BREAKER`: whether a dependency can fail for sustained periods, and what the open-breaker behavior should be.

---

# Observations

- **Purely mechanical (checkable end to end):** `MAINT-OBJECT-SIGNATURES`, `MAINT-OBJECT-ENCAPSULATION`, `MAINT-COMMENT-LENGTH`, `SEC-SECRET-NO-HARDCODE`, `SEC-DEPENDENCY-PINNED`. These are the cheapest to enforce first.
- **Purely judgment:** the Naming rules apart from boolean grammar, `MAINT-FLOW-GUARDS`, `MAINT-TEMPORAL-ORDER` and `SEC-INPUT-VALIDATION`. Only instructions can carry these.
- **Most rules are both.** A tool catches the common surface form, and the agent decides the rest, so the instruction should aim at the part a tool cannot see.
- **Tests count as mechanical.** Several SEC checks are tests the agent writes (denial for another caller's object, identical errors, fail-closed), so the instruction can say to write the test.