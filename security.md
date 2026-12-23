# Security Rules

Rule terminology and interpretation are defined in [Rule Format](rule-format.md).

## Authorization

### SEC-AUTHZ-DEFAULT-DENY [MUST]
Every operation that reads or changes protected data checks authorization on the server, and denies unless a rule explicitly grants access. A new route or handler with no check is open to everyone.

**Check:** does every new entry point name the rule that grants access?

```text
Bad:
  deleteDocument(id) { remove(id) }

Good:
  deleteDocument(caller, id) { require(caller.canDelete(id)); remove(id) }
```

### SEC-AUTHZ-OBJECT-LEVEL [MUST]
Authorize the specific object being accessed, not only that the caller is logged in or holds a role. Otherwise any authenticated caller can read or change another caller's data by changing an identifier.

**Check:** if the caller substitutes an identifier that belongs to someone else, does the request fail?

```text
Bad:
  doc = documents.find(request.documentId)

Good:
  doc = documents.find(request.documentId)
  require(doc.ownerId == caller.id)
```

### SEC-AUTHZ-SERVER-TRUTH [MUST]
Take identity, role and ownership from the server-side session, never from request fields, client-editable cookies or hidden form values. Anything the client sends can be forged.

**Check:** can the caller change who they are or what they may do by editing the request?

```text
Bad:  if (request.body.isAdmin) { ... }
Good: if (session.user.isAdmin) { ... }
```

## Input handling

### SEC-INPUT-INJECTION [MUST]
Never build a query, command or markup by concatenating untrusted input into its text; pass values through parameterized or structured interfaces. Concatenation lets input be read as instructions to the interpreter.

**Check:** does any untrusted value become part of text that an interpreter will parse?

```text
Bad:
  db.run("SELECT * FROM notes WHERE owner = '" + name + "'")

Good:
  db.run("SELECT * FROM notes WHERE owner = ?", [name])
```

### SEC-INPUT-OUTPUT-ENCODING [MUST]
Encode untrusted data for the context it is written into (HTML, attribute, URL, script, header) at the point of output. Input that is harmless in one context can execute in another.

**Check:** is every untrusted value escaped for the exact context it lands in, by the framework or by an explicit call?

```text
Bad:  page.html = "<p>" + comment + "</p>"
Good: page.html = "<p>" + encodeHtml(comment) + "</p>"
```

### SEC-INPUT-VALIDATION [SHOULD]
Validate untrusted input at the boundary against what is allowed (type, length, range, format), and reject what does not match instead of repairing it. Validation shrinks what later code must handle, but it complements the injection and encoding rules and never replaces them.

**Check:** if the input is not what you expect, does the request fail?

```text
Bad:  pageSize = parseInt(request.pageSize) || 10     // accepts -5 and 1000000
Good: pageSize = parseIntInRange(request.pageSize, 1, 100)   // rejects anything else
```

### SEC-INPUT-PATHS [MUST]
Resolve any file path built from untrusted input and confirm it stays inside the intended directory before opening it. Sequences such as `../` otherwise reach files outside it.

**Check:** after resolving the path, does the code verify it is inside the root?

```text
Bad:
  readFile(uploadDir + "/" + name)

Good:
  path = resolve(uploadDir, name)
  require(path.isInside(uploadDir))
  readFile(path)
```

### SEC-INPUT-OUTBOUND-URLS [MUST]
Before fetching a URL supplied by a caller, check its scheme and host against an allowlist, refuse internal addresses, and check again after any redirect. Otherwise the server becomes a proxy into networks the caller cannot reach.

**Check:** can a caller make the server request a host you did not choose?

```text
Bad:  fetch(request.imageUrl)
Good: fetch(requireAllowed(request.imageUrl, allowedHosts))
```

### SEC-INPUT-DESERIALIZATION [MUST]
Never deserialize untrusted data into arbitrary types or with a format that can run code; parse a data-only format and validate its shape. Native object deserialization can execute code chosen by whoever supplied the data.

**Check:** can the incoming data choose which type or code gets instantiated?

```text
Bad:  state = unpickle(request.body)
Good: state = validate(parseJson(request.body), stateSchema)
```

## Secrets

### SEC-SECRET-NO-HARDCODE [MUST]
Never put a secret (key, token, password, certificate) in code, tests, fixtures or committed configuration; read it from the environment or the project's secret store, and use obvious placeholders in examples. A committed secret stays in history after it is deleted.

**Check:** does your diff contain a credential-shaped string?

```text
Bad:  apiKey = "k9f3-real-looking-key"
Good: apiKey = env.require("SERVICE_API_KEY")
```

### SEC-SECRET-NO-LEAK [MUST]
Never write secrets to logs, error messages, URLs or responses. Those outputs outlive the request and travel to places the secret was never meant to reach.

**Check:** does any log line or error include a whole request, header or configuration object?

```text
Bad:  log("calling", url, headers)
Good: log("calling", url.host)
```

## Cryptography

### SEC-CRYPTO-VETTED [MUST]
Use vetted library primitives for hashing, encryption and signing, never your own scheme, and store passwords only with a slow, salted password hash. Fast or home-made schemes fail in ways that look like they work.

**Check:** is every cryptographic operation a call into a maintained library, with passwords going through a password hasher?

```text
Bad:  storedHash = sha256(password)
Good: storedHash = passwordHasher.hash(password)
```

### SEC-CRYPTO-RANDOMNESS [MUST]
Generate tokens, identifiers and keys that must be unguessable with the platform's cryptographically secure random source. Ordinary random generators are predictable from their earlier output.

```text
Bad:  token = random().toString()
Good: token = secureRandomBytes(32)
```

## Dependencies

### SEC-DEPENDENCY-ADD [SHOULD]
Before adding a dependency, confirm it is needed, that the exact package name is the one you intend, and that it is maintained; prefer one already in the project. A name recalled from memory can be misspelled, nonexistent or a lookalike published by an attacker.

**Check:** can you say how you verified that this exact package exists and is the intended one?

```text
Bad:  Add `requets` to the manifest from memory.
Good: Confirm `requests` in the registry, or reuse the HTTP client already in the lockfile.
```

### SEC-DEPENDENCY-PINNED [MUST]
Pin every dependency to a specific version recorded in the project's lockfile, and never depend on a floating "latest". A floating version lets a compromised release enter without anyone reviewing it.

**Check:** does the manifest contain `latest`, `*` or an open-ended range?

```text
Bad:  "parser": "latest"
Good: "parser": "4.2.1"    // recorded in the lockfile
```

## Configuration

### SEC-CONFIG-SECURE-DEFAULTS [SHOULD]
New settings and features default to the safe value, so a missing or forgotten setting leaves the system locked down. Debug modes, verbose errors and permissive access that default to on ship by accident.

**Check:** if the setting is absent in production, is the outcome safe?

```text
Bad:  debug = env.get("DEBUG", true)
Good: debug = env.get("DEBUG", false)
```

## Error handling

### SEC-ERROR-DISCLOSURE [MUST]
Return only what the caller is authorized to know: an unauthorized caller must not be able to distinguish "not found," "not configured" and "disabled," whether by response body, status code or observable timing. Seemingly harmless differences in error responses reveal the existence, configuration or state of a protected resource.

**Check:** could an unauthorized caller tell two different failure states apart by body, status code or response time?

```text
Bad:
  404 "Project not found"
  403 "Project is archived"

Good:
  404 "Not found"    // same body, status and work done before replying, for both cases
```

### SEC-ERROR-FAIL-CLOSED [MUST]
When a security check errors or cannot complete, deny the operation; never let an exception or timeout skip authorization or validation. A check that fails open turns any outage into a bypass.

**Check:** if this check throws, does the operation proceed?

```text
Bad:
  try { allowed = checkAccess(caller, doc) } catch { allowed = true }

Good:
  try { allowed = checkAccess(caller, doc) } catch { allowed = false }
```