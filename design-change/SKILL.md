---
name: design-change
description: >
  Produce or materially revise the technical design, implementation plan, and
  verification plan for an existing Change whose product specification is already
  defined in spec.md. Do not use to invent product requirements, implement
  production code, or perform final verification.
---

# Design Change

## Contract

- Require an existing `spec.md`; treat it as the normative product specification.
- Write technical design, implementation slices, and verification strategy to `plan.md`.
- Record unresolved design decisions, specification contradictions, and blockers in `issues.md`.
- Do not modify production code.
- Small disposable experiments are allowed only to establish a technical fact; do not turn them into hidden implementation.
- Preserve `REQ-*` and `AC-*` traceability in private Change artifacts only.
- Keep Change-specific identifiers (`REQ-*`, `AC-*`, Change IDs, issue and slice IDs) and references to private Change artifacts inside `.memo/` (or the explicitly configured private artifact location). Never introduce or require them in project artifacts, including code, comments, tests, test names, fixtures, configuration, logs, schemas, or public documentation. Use domain terms and observable behavior instead. Existing domain or externally mandated identifiers are not Change-specific metadata.
- Own `goal.md`: define the execution contract from `spec.md` and `plan.md`; do not duplicate the specification, invent requirements, or add a separate approval gate. Use `references/goal-format.md`.
- Define a credible verification method before implementation for every relevant AC.
- Write Change artifacts in Japanese unless the repository or user specifies another language.

## Workflow ownership and supporting skills

Within an active Change workflow, this skill owns the technical design and implementation/verification plan.

If another installed planning skill (for example Superpowers `writing-plans`) is invoked, use its planning discipline without creating a parallel plan. Prefer `.memo/changes/<change-id>/plan.md` as the plan destination and map its tasks/verification steps into the Change format.

Do not let an external planning workflow redefine product requirements; unresolved product behavior belongs back in `draft-change`.

## Workflow

1. Read `spec.md`, existing `issues.md`, and any current `plan.md`. Refuse to design around a known blocking product gap.
2. Inspect the closest existing implementation and only directly affected paths: interfaces, domain logic, persistence, asynchronous boundaries, configuration, migrations, tests, or external integrations as relevant.
3. Identify the smallest technical design that satisfies the Change while matching existing repository structure, naming, and abstraction level.
4. Resolve technical choices that are reversible and implementation-local. Record material unresolved or product-affecting choices as issues instead of guessing.
5. Write `plan.md` with affected components, compatibility/migration concerns, ordered implementation slices, and an AC-oriented verification plan.
6. For each implementation slice, state enough to execute it independently: goal, likely files/components, important dependencies, and the verification that demonstrates the slice is correct. Keep detail proportional; do not script obvious code line by line.
7. Map each AC to verification commands, paths, or behavior-based test names in `plan.md`; never require IDs embedded in the artifacts being verified.
8. Check traceability: every relevant AC must have a plausible verification method, and every material design element must serve the Change rather than speculative future needs.
9. Write or refresh `goal.md` before setting `Ready for Implementation`. Include scope, required checks, completion/stop conditions, and any explicitly authorized execution limits. Reconcile stale contracts and mark superseded evidence invalid.

## Design rules

- Prefer an existing project pattern over introducing a new abstraction with equivalent behavior.
- Minimize cross-cutting changes and migration surface.
- Prefer slices that can be independently implemented and checked over large mixed-purpose batches.
- Treat compatibility, data migration, retries/idempotency, authorization, and failure semantics as first-class only when the Change or affected path makes them relevant.
- Record Alternatives Considered only when alternatives were actually compared and the decision would be useful later.
- Do not add optional frameworks, layers, extensibility points, or generalized infrastructure without a Change-driven need.

## Verification-first planning

For each relevant AC, `plan.md` should identify the strongest practical evidence before implementation begins. Examples include focused automated tests, integration checks, migration dry-runs, API/database observations, runtime reproduction, or bounded structural inspection.

A verification method must be capable of detecting a violation of the AC. Avoid tautological checks that merely restate implementation structure.

## Stop conditions

Do not set `Ready for Implementation` when:

- a blocking product issue remains unresolved;
- the proposed design contradicts `spec.md`;
- a required compatibility or migration strategy is unknown;
- an external interface or data contract is materially ambiguous;
- one or more acceptance criteria have no credible verification path;
- the Goal contract is missing, inconsistent with the current specification/plan, or would require unauthorized work.

When the design is implementable without inventing product behavior, set Status to `Ready for Implementation`.

## Completion report

Report the major design decisions, implementation slices, important migration/compatibility points, unresolved issues, and the resulting status. Prefer delta over restating the Change.
