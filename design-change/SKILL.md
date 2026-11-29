---
name: design-change
description: >
  Produce or materially revise the technical design, implementation plan, and
  verification plan for an existing Change whose product specification is already
  defined in spec.md. Do not use to invent product requirements, implement
  production code, or perform final verification.
---

# Design Change

Use `spec.md` as normative. Own the technical design, implementation scope, slices and verification plan in `plan.md`, the execution contract in `goal.md`, and design issues in `issues.md`. Use Japanese for Change artifacts unless the user or repository specifies another language. Keep private Change identifiers and notes out of project artifacts. Design may use disposable experiments to resolve technical facts. Production edits belong to implementation.

## Decisions and deliverables

- Consult existing design, issues, specifications and directly affected code and contracts. Resolve reversible, low-risk technical choices within established policy and record the basis of material decisions. Ask only when sources cannot resolve a decision material to product behavior, external contracts, substantial risk or irreversible change. Stop asking when further answers would not materially improve the design.
- Keep findings outside the approved scope as separate candidates where useful. Return blocking product questions and contradictions to draft. Incorporate any optional planning support into the existing plan under the same scope, constraints, outputs, budget, readiness boundary and exit criteria.
- Apply user and host limits to design work, including investigation, technical experiments, questions and approvals. If a limit prevents resolving a blocker, record it without advancing readiness.
- Describe affected components, dependencies, material compatibility or migration decisions, and slices that can be implemented and checked independently where practical. Map every relevant AC to a credible verification method capable of detecting violations. Reference paths, commands or behavior-based test names from private notes.
- Use [goal format](references/goal-format.md) for execution scope, constraints, budget and exit criteria. Reconcile affected contracts and invalidate stale evidence after material revisions.

## Exit criteria

Set `Ready for Implementation` only when the design conforms to the specification, blocking decisions are resolved, material interfaces and compatibility or migration obligations are understood, every relevant AC has a credible check, and the execution contract is consistent and authorized. Otherwise retain `Ready for Design` for design blockers or return product blockers to `Draft`. Report material decisions, verification approach, blockers and status. Approval establishes authority to proceed. Verification establishes quality.
