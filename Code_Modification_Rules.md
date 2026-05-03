# Code Modification Rules

## Purpose

These rules define how code changes should be made.

## Rules

- Do not touch existing implementation unless the task requires it.
- Keep changes scoped to the requested behavior.
- Avoid formatting churn in unrelated files.
- Do not rename files, classes, methods, or providers unless necessary.
- Do not remove existing comments, logs, or TODOs unless the task explicitly includes cleanup.
- Preserve public APIs unless the caller impact has been checked.
- When changing behavior, update all affected call sites.
- When fixing a bug, address the root cause rather than hiding the symptom.
- Do not introduce temporary hardcoded values unless clearly marked and approved.
- Prefer explicit, readable code over clever shortcuts.

## Before Editing

- Identify the files involved.
- Understand the current flow.
- Check whether there are existing helpers or patterns.
- Make the smallest practical change.
