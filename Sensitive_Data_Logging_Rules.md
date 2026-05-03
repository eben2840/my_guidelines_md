# Sensitive Data Logging Rules

## Purpose

These rules prevent logs from exposing private user data or authentication details.

## Rules

- Do not log authentication tokens, passwords, private keys, or session values.
- Do not log patient-sensitive data or private clinical data.
- Avoid logging full request or response bodies when sensitive data may exist.
- Log safe context such as operation name, feature name, status code, and short failure reason.
- Remove temporary debug logs before production work is complete.

## Expected Outcome

Logs should help diagnose failures without exposing sensitive user or system data.
