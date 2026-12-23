# Agent Instructions

## Core Rule: Ask First

Before writing code, stop and check:
- Is the requirement unambiguous? If not, ask.
- Does an existing implementation already do this? Search first.
- Is there an established pattern in this repo for this kind of change? If not, ask before inventing one.

Never guess at intent. A short clarifying question is always cheaper than wrong code.

## Reuse Before Create

- Search the codebase for similar functions, classes, or modules **before** writing new ones.
- If something close exists, extend or refactor it instead of duplicating.
- If nothing exists, say so explicitly and ask whether a new abstraction is wanted.
- Do not add helper utilities, wrappers, or abstractions unless they are immediately used in the current change.

## Minimal Diff

- Change only what the task requires.
- Do not reformat, rename, or "clean up" unrelated code.
- Do not add speculative features, configuration options, or backward-compatibility shims.
- If a change touches more than <N> files unexpectedly, stop and confirm.

## Code Style

- For Java code, use Google Java Style (https://google.github.io/styleguide/javaguide.html) as the default guide for new code.
- Existing file/project conventions take precedence (indentation, imports, encoding, line endings); do not reformat unrelated code.

## Verification

- After any edit, run: `<build/typecheck command>`
- Before finishing, run: `<test command>`
- Do not report a task as done unless these pass (or you explicitly state why they could not be run).

## Boundaries

- Do not edit: `<generated dirs, lockfiles, vendored code, infra>`
- Do not introduce new dependencies without asking.
- Do not change public interfaces or database schemas without explicit confirmation.

## When Stuck

- If you cannot find an existing pattern, say: "No existing implementation found for X. Should I create a new one, or is there a preferred location?"
- If a requirement conflicts with an existing rule in this file, surface the conflict instead of picking a side silently.