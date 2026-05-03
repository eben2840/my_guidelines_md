# Security Rules

## Purpose

These rules protect users, credentials, and sensitive data.

## Rules

- Never commit secrets, tokens, passwords, or private keys.
- Do not log authentication tokens or patient-sensitive data.
- Keep environment-specific values in configuration.
- Avoid hardcoded production credentials.
- Use secure storage for sensitive runtime credentials where appropriate.
- Validate external input before using it.
- Avoid exposing stack traces directly to end users.
- Use HTTPS for production endpoints.
- Keep cleartext HTTP limited to local development when unavoidable.
- Review API calls for authorization and data exposure risks.

## Sensitive Data

Treat patient data, authentication data, and webhook URLs as sensitive. They should be handled carefully in logs, errors, screenshots, and documentation.
