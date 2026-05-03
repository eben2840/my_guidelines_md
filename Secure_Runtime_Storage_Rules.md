# Secure Runtime Storage Rules

## Purpose

These rules define how sensitive runtime credentials should be stored.

## Rules

- Use secure storage for sensitive runtime credentials where appropriate.
- Do not store tokens, passwords, or private keys in plain text storage.
- Avoid keeping sensitive values in memory longer than needed.
- Clear sensitive state on logout or account switch.
- Keep storage choices consistent with the platform and existing project patterns.

## Expected Outcome

Runtime credentials should be stored only where they are needed and protected from casual exposure.
