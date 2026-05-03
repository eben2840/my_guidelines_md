# Architectural Rules

## Purpose

These rules keep the application structure understandable and consistent.

## Rules

- Keep business logic out of UI widgets when a provider, service, repository, or domain layer is more appropriate.
- Do not introduce new architectural patterns unless they clearly fit the existing codebase.
- Keep feature-specific code inside the relevant feature area.
- Shared utilities should be placed only where multiple features genuinely need them.
- Keep configuration centralized and avoid duplicating base URLs, keys, routes, or constants.
- Prefer dependency injection through existing provider patterns over global mutable state.
- Avoid tight coupling between UI screens and networking code.
- Do not make low-level services depend on presentation-layer classes.
- Keep models responsible for data shape, not side effects.
- Keep routing decisions centralized where the existing router expects them.

## Expected Outcome

New work should feel like it belongs to the current application instead of looking like a separate implementation style.
