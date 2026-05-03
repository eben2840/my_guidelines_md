# Local HTTP Rules

## Purpose

These rules define when cleartext HTTP is acceptable.

## Rules

- Keep cleartext HTTP limited to local development when unavoidable.
- Do not use local HTTP exceptions for production endpoints.
- Document local HTTP requirements when they are needed for development.
- Keep local exceptions narrow and easy to remove.
- Verify production builds use secure endpoint configuration.

## Expected Outcome

Cleartext HTTP should be limited, intentional, and never leak into production behavior.
