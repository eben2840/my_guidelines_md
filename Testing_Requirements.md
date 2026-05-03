# Testing Requirements

## Purpose

These rules define when and how work should be tested.

## Rules

- Run focused tests for changed behavior when tests exist.
- Add tests for logic that is reused, complex, or high risk.
- Test error paths, not only success paths.
- Verify provider behavior when state transitions are changed.
- Verify UI flows when navigation, loading, or error states are changed.
- Do not skip testing silently.
- If tests cannot be run, explain why.
- Keep tests deterministic.
- Avoid tests that depend on live external services unless clearly marked.
- Use manual verification steps when automated tests are not practical.

## Suggested Checks

- Static analysis for Dart and Flutter changes.
- Unit tests for repositories, models, and providers.
- Widget tests for important UI states.
- Manual smoke tests for end-to-end flows.
