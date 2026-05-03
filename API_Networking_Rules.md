# API and Networking Rules

## Purpose

These rules define how external services and network calls should be handled.

## Rules

- Keep API calls inside service or repository layers.
- Do not call APIs directly from UI widgets.
- Use configured base URLs instead of hardcoded endpoints.
- Handle timeouts, non-success responses, and malformed responses.
- Map API responses into typed models when data is reused.
- Keep authentication and authorization behavior explicit.
- Avoid logging full request or response bodies when sensitive data may exist.
- Include endpoint path, status code, and operation name in safe error context.
- Keep retry behavior intentional and limited.
- Do not silently ignore failed network calls.

## Expected Outcome

Network behavior should be predictable, testable, and safe for sensitive data.
