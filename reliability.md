# Reliability Rules

Rule terminology and interpretation are defined in [Rule Format](rule-format.md).

Reliability faults live in how components connect, not in any single line, so a diff review does not show them. The infrastructure is decided, but every connection the code makes to it is in scope: for each new outbound call, queue operation, write, scheduled job or setting, ask what happens when it is slow, down, duplicated, out of order, far larger, far more frequent or interrupted halfway. The rules below give the required answers.

## Dependencies

### REL-DEPENDENCY-TIMEOUT [MUST]
Every call that leaves the process (network request, database query, subprocess, queue operation) sets an explicit timeout; never rely on a library default. A hung call holds its thread or connection until the pool is exhausted, which takes down callers that never touched the failing dependency.

**Check:** for each outbound call, can you point to the line that sets its timeout?

```text
Bad:
  response = http.get(url)

Good:
  response = http.get(url, timeout = 2s)
```

### REL-DEPENDENCY-CIRCUIT-BREAKER [SHOULD]
Make calls to a dependency that can fail for sustained periods fail fast after repeated failures, using the project's existing circuit breaker or equivalent. A timeout bounds each call, but a dead dependency still costs every request a full timeout; failing fast stops paying that cost.

Exception: NO-INFRASTRUCTURE, ONE-OFF.

Debt: This call should fail fast after repeated failures.

**Check:** if the dependency hung for ten minutes, what would the thousandth request do?

```text
Bad:
  every request waits out the 2s timeout

Good:
  breaker.call(() => http.get(url, timeout = 2s))   // fails fast while open
```