# Change artifact format

Use the repository's existing Change format when one clearly exists. Otherwise use this compact structure.

## spec.md

```markdown
# <Change title>

Status: Draft | Ready for Design | Ready for Implementation | Implementing | Ready for Verification | Implemented

## Context

## Goals

## Non-goals

## Requirements

### REQ-001 — <short name>
<Normative product requirement>

## Acceptance Criteria

### AC-001 — <short name>
<Observable condition that demonstrates one or more requirements are satisfied>

Covers: REQ-001

## Constraints

## Decisions
```

Rules:

- `REQ-*` describes required product/system behavior, not implementation steps.
- `AC-*` must be observable and falsifiable where practical.
- One AC may cover multiple requirements; one requirement may require multiple ACs.
- Stable IDs should survive wording edits. Do not renumber existing IDs merely for aesthetics.
- Include Alternatives only when alternatives were actually compared and the comparison matters.

## plan.md

```markdown
# Technical plan

## Technical Design

## Affected Components

## Interfaces / Data Model

## Migration / Compatibility

## Implementation Plan

### Slice 1 — <goal>

- Components/files: <likely locations>
- Depends on: <slice/decision if any>
- Verification: <focused check that demonstrates the slice>

## Verification Plan

| AC | Verification | Result | Evidence |
|---|---|---|---|
| AC-001 | <test/check> | pending | |

## Verification Results

| AC | Check / test selector | Result | Evidence / evaluated state |
|---|---|---|---|

## Execution Checkpoint

- Scope / base / observed revision and dirty-state context:
- Completed slices / remaining items:
- Last check and failed attempts:
- Next action / blockers:
- Metadata isolation check (scope / result / findings):
```

Guidance:

- Implementation slices should be independently executable/checkable where practical.
- Include exact file names, interfaces, or commands when they are material to the design; do not expand obvious edits into line-by-line scripts.
- Define verification before implementation for every relevant AC.
- In final verification, use `pass`, `fail`, `not verified`, or an equally explicit repository convention. Never use an ambiguous positive result for missing evidence.
- Keep all REQ/AC/Change/issue/slice IDs and private artifact references within private notes. Trace from AC to paths, symbols, commands or behavior-based test names, not the reverse.
- `goal.md` is owned by design-change; use its goal-format reference. Legacy Changes without it may use a derived execution contract when sufficient inputs exist.
- Evidence should describe current observed facts; store bulky raw output under `evidence/` when useful.

Omit sections that are genuinely irrelevant rather than filling them with boilerplate.

## issues.md

```markdown
# Change issues

## ISSUE-001 — <short name>

Type: requirement | design | implementation | verification
Blocking: yes | no
Status: open | resolved
Owner phase: draft-change | design-change | implement-change | verify-change

### Problem

### Resolution
```

Resolved issues may remain for decision history when useful. Do not let `issues.md` become a general task log.
