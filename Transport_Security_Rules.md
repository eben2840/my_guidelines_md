# Transport Security Rules

## Purpose

These rules keep network communication protected in production.

## Rules

- Use HTTPS for production endpoints.
- Do not send credentials, tokens, or sensitive data over cleartext production connections.
- Keep endpoint configuration centralized.
- Treat certificate or TLS failures as security-relevant issues.
- Do not bypass transport security checks without explicit approval.

## Expected Outcome

Production network traffic should be protected from interception and accidental exposure.
