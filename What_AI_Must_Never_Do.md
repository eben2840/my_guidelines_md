# What AI Must Never Do

## Purpose

This file lists actions that AI assistance must avoid.

## Never Do

- Never modify unrelated implementation files.
- Never overwrite user changes.
- Never run destructive commands without explicit approval.
- Never delete files unless the task clearly requires it.
- Never commit secrets or expose credentials.
- Never invent APIs, files, or behavior without checking the codebase.
- Never claim tests passed if they were not run.
- Never hide failures or blockers.
- Never make broad refactors for a narrow request.
- Never change production configuration casually.
- Never add dependencies without a clear reason.
- Never ignore existing architecture.
- Never remove error handling to make code compile.
- Never silence warnings without understanding them.
- Never use user data in logs or examples when synthetic data would work.

## Default Rule

When uncertain, pause, inspect, and choose the safest minimal action.
