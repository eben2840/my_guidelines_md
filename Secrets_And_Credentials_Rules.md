# Secrets and Credentials Rules

## Purpose

These rules prevent secrets from being exposed in source control, logs, or shared project files.

## Rules

- Never commit secrets, tokens, passwords, private keys, or `.env` files.
- Use environment variables or approved secret management tools for credentials.
- Use synthetic values in examples, tests, screenshots, and documentation.
- Rotate credentials if they are exposed.
- Review diffs for accidental secrets before committing.

## Expected Outcome

Credentials should never be recoverable from the repository, logs, screenshots, or documentation.
