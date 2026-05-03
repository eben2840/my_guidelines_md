# Preferred Development Workflow

## Purpose

This workflow keeps changes controlled and verifiable.

## Workflow

1. Understand the request.
2. Inspect the relevant files.
3. Identify the smallest safe change.
4. Make the change.
5. Run focused checks.
6. Review the diff.
7. Summarize the result.

## For Bugs

- Reproduce or identify the failing path.
- Use logs and stack traces to locate the source.
- Fix the root cause.
- Add or update tests when risk justifies it.
- Verify the failing path no longer fails.

## For Features

- Confirm the existing pattern.
- Add the feature in the correct layer.
- Handle loading, error, and empty states where relevant.
- Keep UI and logic separated.
- Verify the user flow.

## For Documentation-Only Work

- Do not modify implementation files.
- Keep documentation clear and actionable.
- Match requested file names and folder structure.
