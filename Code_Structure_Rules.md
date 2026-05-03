# Code Structure Rules

## Purpose

These rules describe how files and folders should be organized.

## Rules

- Place UI screens under the presentation layer.
- Place providers under the provider structure already used by the app.
- Place configuration under the config area.
- Place service and API logic under service or repository layers.
- Keep feature widgets close to the feature they support.
- Avoid dumping unrelated helpers into generic utility files.
- Use index/export files only when they improve import clarity.
- Keep file names lowercase with underscores where that matches existing Dart style.
- Keep one primary class or concept per file when practical.
- Do not create new folders for one-off code unless it improves clarity.

## Expected Outcome

Developers should be able to find code by feature, responsibility, and layer without guessing.
