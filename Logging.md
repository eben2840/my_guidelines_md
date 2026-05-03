# Logging

## Purpose

These rules define how logs should be used.

## Rules

- Log events that help diagnose real failures.
- Avoid noisy logs that fire on every rebuild unless actively debugging.
- Do not log secrets, tokens, credentials, or private clinical data.
- Prefer structured, consistent messages for API and provider flows.
- Remove temporary debug logs before production work is complete.
- Keep error logs actionable.
- Include operation names when logging network calls.
- Avoid logging full response bodies when they may contain sensitive data.
- Use debug-only logging where possible.
- Do not rely on logs as the only error handling mechanism.

## Useful Log Context

- Feature or provider name.
- Operation being performed.
- Endpoint path, not necessarily full sensitive URL.
- Status code.
- Short failure reason.
