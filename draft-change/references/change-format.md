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

Keep stable IDs across revisions. Map each AC to the requirements it covers.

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

Omit irrelevant sections. Record current evidence and distinguish pass, fail and not verified. Trace from private notes to paths, symbols, commands or behavior-based test names. Use the evidence directory for detailed output when useful.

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
