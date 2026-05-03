# User-Facing Error Security Rules

## Purpose

These rules prevent sensitive technical details from being exposed to users.

## Rules

- Avoid exposing stack traces directly to end users.
- Do not show tokens, credentials, private URLs, or sensitive data in user-facing errors.
- Convert low-level failures into clear user-appropriate messages.
- Keep technical details available in safe debug logs where appropriate.
- Include only the context users need to understand what happened and what they can do next.

## Expected Outcome

Users should receive clear error messages without seeing private implementation or security details.
