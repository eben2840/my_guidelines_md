# Production Environment Rules

## Purpose

These rules protect live users, production data, and production systems.

## Rules

- Treat production as the live user environment.
- Do not test risky or experimental behavior directly in production.
- Use production credentials only for production systems.
- Do not expose production credentials in local files, logs, screenshots, or documentation.
- Keep production configuration explicit and reviewed.
- Use HTTPS for production endpoints.
- Avoid cleartext HTTP, debug flags, mock services, or sandbox endpoints in production builds.
- Verify production changes with focused checks before release.
- Monitor production-impacting changes where appropriate.
- Roll back or escalate quickly when production behavior is unsafe.

## Expected Outcome

Production should remain stable, secure, and clearly separated from development and sandbox work.
