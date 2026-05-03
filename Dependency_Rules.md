# Dependency Rules

## Purpose

These rules control how dependencies are added or used.

## Rules

- Do not add new packages unless the existing project cannot reasonably solve the problem.
- Check whether a dependency already exists before introducing another one.
- Prefer stable, maintained packages with clear documentation.
- Avoid large dependencies for small utility needs.
- Do not add overlapping packages that solve the same problem.
- Keep package versions compatible with the current Flutter and Dart setup.
- Update lockfiles only when dependency changes require it.
- Do not remove dependencies without confirming they are unused.
- Avoid depending on presentation code from service or domain layers.
- Keep platform-specific dependencies isolated where practical.

## Approval Standard

A new dependency should have a clear reason, a clear owner, and a clear benefit.
