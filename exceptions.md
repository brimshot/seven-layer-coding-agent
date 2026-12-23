# Named Exceptions

A rule's `Exception:` line lists names from this file, and may add one rule-specific case in plain words. Using a listed exception is compliance, not a violation, even for a MUST. Report each one you use in your summary, with the rule ID.

## NO-INFRASTRUCTURE

The rule needs infrastructure the project does not have, confirmed by searching the project (for example, shared state for a circuit breaker, or a secret store). Do not build it. Apply the parts of the rule that need none, and leave a [DEBT marker](rule-format.md) at the affected code, with the reason "no components available". In your summary, state the risk and what would close the gap.

## ONE-OFF

The code runs once or is discarded, and cannot cascade or persist: a one-time script, a single-run migration. Apply the rule where it is cheap, and state in your summary why the code is one-off.

## FRAMEWORK-CONSTRAINT

A framework or library API accepts nothing else. Use the narrowest form the API allows, and say why in a comment at the call.

## LEGACY-PATTERN

The code you are extending already breaks the rule, and following the rule would mean changing signatures or call sites beyond this change (for example, a class whose dependencies are set through setters). Match the existing shape for the smallest addition needed, never in a new class, and leave a [DEBT marker](rule-format.md) with the reason "out of scope for this change". Listed only on rules that have a `Debt:` line.