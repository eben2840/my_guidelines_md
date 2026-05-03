# State Management Rules

## Purpose

These rules keep app state predictable, focused, and easy to debug.

## Rules

- Follow the provider patterns already used by the project.
- Keep provider responsibilities focused.
- Do not mix unrelated state in one provider.
- Represent loading, data, empty, and error states clearly.
- Avoid side effects that are hard to trace.
- Keep async state transitions predictable.
- Dispose controllers, subscriptions, and listeners when needed.
- Do not introduce a new state management system unless clearly justified.
- Keep derived state close to the source of truth.
- Verify provider behavior when state transitions are changed.

## Expected Outcome

State should be easy to reason about from the UI through the provider, service, and repository layers.
