# CBP-918: Add UserPromptSubmit hook attachments field (v2.1.348)

## Summary
v2.1.348 adds `attachments` to the input of `UserPromptSubmit` hooks: the images and documents sent with the prompt, with a file path for each image.

## Source
Claude Code v2.1.348

## Assessment
The hook events table in `src/pages/practices.html` lists `UserPromptSubmit` with a brief description and no detail on its input fields. This is a small, direct addition.

## Plan
Append a sentence to the `UserPromptSubmit` row in the hook events table in `src/pages/practices.html` noting the new `attachments` field, then run both build scripts.

## Acceptance Criteria
- [x] The `UserPromptSubmit` row notes the new `attachments` input field.
