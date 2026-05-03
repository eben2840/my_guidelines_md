# Sandbox Environment Rules

## Purpose

These rules define how sandbox and non-production environments should be used.

## Rules

- Use sandbox environments for development, testing, demos, and safe verification.
- Keep sandbox credentials separate from production credentials.
- Use synthetic or approved test data whenever possible.
- Do not treat sandbox behavior as proof that production behavior is identical.
- Clearly label sandbox URLs, keys, accounts, and configuration.
- Avoid connecting sandbox builds to production services.
- Reset or clean sandbox data when it becomes misleading or unsafe.
- Document sandbox setup steps that developers need to run or test the app.

## Expected Outcome

Sandbox environments should make testing safer without risking production data, credentials, or user workflows.
