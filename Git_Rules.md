# Git Rules

## Purpose

These rules keep version control history clean, focused, and safe.

## Rules

- Work on the appropriate branch for the task.
- Do not commit unrelated changes.
- Review the diff before committing.
- Keep commits focused on one clear purpose.
- Use descriptive commit messages that explain the change.
- Do not rewrite shared history without explicit approval.
- Do not commit secrets, tokens, passwords, private keys, or `.env` files.
- Do not commit generated files unless the project expects them.
- Do not revert user changes unless explicitly requested.
- Keep lockfile changes only when dependency changes require them.

## Expected Outcome

Git history should make it clear what changed, why it changed, and which files were intentionally included.
