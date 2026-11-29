---
name: draft-change
description: >
  Create a new Change product specification or materially revise an existing one
  from a request, source material, or current behavior. Use for requirement
  discovery and Change-wide specification changes. Do not use for technical design,
  production implementation, final verification, or resolving only a concrete existing
  issue whose owning phase is already known. Trivial mechanical edits do not require a
  Change unless a Change artifact is explicitly requested.
---

# Draft Change

## Contract

- Work in `.memo/changes/<change-id>/` unless the repository defines another Change location.
- Treat `spec.md` as the normative product specification.
- Use `issues.md` for unresolved product decisions, contradictions, and blockers.
- `plan.md` may be created as an empty/skeletal artifact, but technical design belongs to `design-change`.
- Source material is evidence, not specification. Do not copy ambiguity into normative requirements.
- Do not modify production code.
- Do not invent product requirements to close gaps.
- Preserve stable `REQ-*` and `AC-*` identifiers across revisions.
- Keep Change-specific identifiers (`REQ-*`, `AC-*`, Change IDs, issue and slice IDs) and references to private Change artifacts inside `.memo/` (or the explicitly configured private artifact location). Never introduce or require them in project artifacts, including code, comments, tests, test names, fixtures, configuration, logs, schemas, or public documentation. Use domain terms and observable behavior instead. Existing domain or externally mandated identifiers are not Change-specific metadata.
- Write Change artifacts in Japanese unless the repository or user specifies another language. Preserve identifiers and externally defined terms when appropriate.

Read `references/change-format.md` when creating Change artifacts. Read `references/source-analysis.md` only when external files, screenshots, tickets, spreadsheets, emails, or other source material materially affect the requirements.

## Workflow ownership and supporting skills

Within an active Change workflow, this skill owns requirement discovery and the normative product specification.

If another installed workflow (for example Superpowers `brainstorming`) must be invoked, use it only as a supporting discovery technique. Do not create a competing normative specification, a duplicate design artifact, or a second approval gate. Consolidate relevant outcomes into `spec.md` or `issues.md`.

## Workflow

1. Identify the Change scope, target behavior, and the smallest useful boundary for the change.
2. Inspect the closest existing feature and only the directly affected execution paths needed to understand current behavior.
3. Extract product requirements, constraints, non-goals, assumptions, and acceptance criteria. Assign stable `REQ-*` and `AC-*` IDs.
4. Separate unresolved product decisions and contradictions into `issues.md`; do not bury them in prose.
5. Write or revise `spec.md`, keeping implementation choices out unless they are true product or compatibility constraints.
6. If requirements materially change, invalidate the affected plan, Goal contract, and evidence; do not leave the Change eligible for execution until the owning phases reconcile them.
7. Check that each requirement is testable or is linked to at least one acceptance criterion, then determine the Change status.

## Investigation bounds

- Prefer current code and current behavior over broad repository exploration.
- Inspect Git history only when the current implementation does not explain an important design/compatibility constraint.
- Inspect hidden spreadsheet regions, metadata, generated files, or indirect sources only when references, contradictions, or missing requirements make them relevant.
- Stop investigating once additional exploration is unlikely to change the product specification.

## Stop conditions

Do not set `Ready for Design` when any of the following is true:

- a blocking product decision is unresolved;
- two normative requirements conflict;
- an acceptance criterion cannot be stated without inventing product behavior;
- the requested behavior cannot be distinguished from current behavior well enough to design it safely.

When the product specification is sufficiently complete for technical design, set Status to `Ready for Design`.

## Completion report

Report only material deltas: major requirements/decisions, unresolved issues, status, and any source ambiguity that still matters.
