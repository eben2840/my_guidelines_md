# Environment Configuration Security Rules

## Purpose

These rules keep environment-specific values controlled and easy to audit.

## Rules

- Keep environment-specific values in configuration.
- Do not hardcode base URLs, credentials, keys, or production values in implementation code.
- Keep development, staging, and production configuration clearly separated.
- Keep sandbox configuration clearly separated from production configuration.
- Document required environment variables without exposing real values.
- Avoid changing production configuration casually.
- Verify the active environment before running risky operations.

## Expected Outcome

Configuration should be explicit, environment-aware, and safe to review.
