# Source analysis

Use this reference only when source material materially affects requirements.

## Principles

- Treat source material as evidence about intent or current behavior, never as automatically normative specification.
- Distinguish explicit requirements from examples, historical behavior, incidental formatting, and inferred intent.
- Preserve important ambiguities instead of resolving them by guesswork.
- Prefer the minimum source inspection needed to decide the Change.

## Useful classifications

For each material statement, classify it mentally or explicitly when needed as one of:

- explicit requirement;
- current behavior;
- example;
- constraint;
- assumption;
- contradiction;
- unresolved product decision.

## Conditional inspection

Only inspect secondary or hidden material when it can change the requirements. Examples include:

- hidden sheets/rows/columns when formulas or references point to them;
- file metadata when version/date/origin affects interpretation;
- screenshots when visual state is part of the required behavior;
- Git history when current code cannot explain a compatibility constraint;
- attached examples when they are the only evidence for an edge case.

Stop when further inspection is unlikely to change `spec.md` or `issues.md`.
