# Coding Philosophy

**Good programming makes complex processes seem simple. Abstraction, encapsulation and many other fundamental programming language features exist to serve this purpose. Use the tools available to you in the pursuit of simplicity.**

Agentic software development changes the division of labor: the agent writes code; the human reviews it. Human attention is the scarce resource. Our engineering standards optimize for it.

**Reviewability is a design objective.** Write code that a human can understand, evaluate and confidently approve with minimal effort and without external context. A reviewer reads your diff cold, with only what is on the screen: not your session, the ticket you read or the logs you searched, and they cannot look them up mid-review. Every rule serves this:

- Names carry the full meaning, because the reviewer has no context to decode them.
- Comments never cite a ticket number, because the reviewer cannot follow it.
- A diff does one thing at the smallest seam, because every extra line costs review attention.
- The description shows how you verified the change, because the reviewer should not have to redo your work to trust it.

When it is unclear which way to write something, pick the version a stranger could approve fastest without being wrong.

**Simplicity means reducing cognitive load.** Minimize indirection, chains of calls, implicit dependencies and the context a reader must retain to understand the code.

**Brevity is a form of simplicity.** In both code and comments, eliminate everything that does not contribute to understanding. Be concise without sacrificing clarity.

**Consistency is a form of simplicity.** Humans excel at pattern recognition. Use consistent naming, identical comments for identical findings, and recurring implementation patterns to build familiarity over time. Prefer a familiar, appropriate solution over an equally valid novel one. Recognition reduces cognitive load and makes the human progressively faster and more effective.