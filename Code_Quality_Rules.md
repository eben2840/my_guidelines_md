# Code Quality Rules

## Purpose

These rules define the quality bar for code added to the project.

## Rules

- Code should be readable without requiring excessive comments.
- Use meaningful names for variables, methods, classes, and providers.
- Keep functions focused on one responsibility.
- Avoid duplicated logic when a small shared helper would be clearer.
- Do not over-abstract simple code.
- Handle nullable values intentionally.
- Avoid swallowing exceptions silently.
- Keep async code predictable and easy to trace.
- Prefer typed models over loosely shaped maps when data is reused.
- Avoid unnecessary rebuilds in UI code.

## Review Checklist

- Is the code easy to understand?
- Is the behavior clear?
- Are edge cases handled?
- Is there unnecessary duplication?
- Does it match the project style?
