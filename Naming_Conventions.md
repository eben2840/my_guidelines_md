# Naming Conventions

## Purpose

These rules keep names consistent and searchable.

## Rules

- Use descriptive names that explain purpose.
- Follow Dart naming conventions.
- Use PascalCase for classes and enums.
- Use camelCase for variables, methods, and providers.
- Use lowercase_with_underscores for Dart file names.
- Name providers after the state or behavior they expose.
- Name repositories after the external resource or domain they manage.
- Avoid vague names like `data`, `helper`, `manager`, or `util` unless the scope is obvious.
- Keep boolean names readable, such as `isLoading`, `hasError`, or `canSubmit`.
- Keep environment variable names uppercase with underscores.

## Good Names

- `transferredAppsProvider`
- `MiniAppRepository`
- `fetchMiniApps`
- `miniAppBaseUrl`

## Poor Names

- `doStuff`
- `handleData`
- `temp`
- `NewProvider`
