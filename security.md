# Security Rules

## Error Handling

- **SEC-ERROR-DISCLOSURE — Errors must not disclose protected information.** Return only what the caller is authorized to know. Seemingly harmless differences in error responses can reveal the existence, configuration or state of a protected resource. An unauthorized caller must not be able to distinguish between "account not found," "account not configured," and "account disabled." This applies to response bodies, status codes and observable timing differences.
