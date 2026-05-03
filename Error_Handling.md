# Error Handling

## Purpose

These rules define how errors should be handled and surfaced.

## Rules

- Handle expected failures explicitly.
- Do not hide errors with empty catch blocks.
- Include useful context in error messages.
- Avoid exposing secrets, tokens, or private user data in errors.
- Convert low-level errors into user-appropriate messages at the UI boundary.
- Keep technical error details available for debugging where appropriate.
- Use timeouts for network operations that can hang.
- Show loading, empty, error, and success states where users need them.
- Avoid crashing the app for recoverable failures.
- Preserve original error information when wrapping exceptions.

## Network Errors

For API failures, include enough context to identify the endpoint, status code, and failing operation without leaking sensitive data.
