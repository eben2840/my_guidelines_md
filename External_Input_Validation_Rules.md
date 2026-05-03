# External Input Validation Rules

## Purpose

These rules reduce risk from untrusted or malformed input.

## Rules

- Validate external input before using it.
- Treat API responses, user input, deep links, files, and webhooks as untrusted by default.
- Check required fields before relying on them.
- Handle malformed or missing data without crashing the app.
- Avoid passing unvalidated input into queries, routes, commands, or sensitive operations.

## Expected Outcome

External input should be checked before it affects app behavior, storage, navigation, or API calls.
