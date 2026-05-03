# API Authorization Security Rules

## Purpose

These rules reduce authorization and data exposure risks in API usage.

## Rules

- Review API calls for authorization and data exposure risks.
- Confirm requests include the correct authentication context where required.
- Do not expose data from one user, tenant, or organization to another.
- Keep authorization assumptions close to the service or repository that makes the request.
- Handle unauthorized and forbidden responses explicitly.

## Expected Outcome

API behavior should protect private data and fail safely when authorization is missing or invalid.
