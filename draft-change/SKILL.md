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

Turn agreed direction into a verifiable product specification. Work in `.memo/changes/<change-id>/` or the repository's private Change location. Own `spec.md` (normative behavior, scope, constraints and observable acceptance criteria) and product issues in `issues.md`. Leave technical design and production edits to their owners. A skeletal `plan.md` is optional. Use Japanese for Change artifacts unless the user or repository specifies another language.

## Inputs and decisions

Accept requests, current behavior, and discussion handoffs from any environment. A handoff may include Background, Objective, Scope, Out of Scope, Agreed Decisions, Open Decisions, Assumptions and References. Use the supplied information directly, with no separate handoff artifact or repeated confirmation of agreed decisions. Read [change format](references/change-format.md) when creating artifacts and [source analysis](references/source-analysis.md) when source material materially affects requirements.

- Resolve what existing specifications, code and relevant sources can establish. Bound investigation to evidence that could affect the Change and honor user and host limits, including limits on questions and approvals.
- Make low-risk, reversible choices within existing policy and record material decisions and their basis. Ask about unresolved product behavior, external contracts, material risk or irreversible changes when the answer could materially affect the specification. Leave unknown product requirements open in `issues.md`. End questions once material decisions are resolved and further answers would add no substantive value.
- Keep out-of-scope findings outside the current Change. Record a separate candidate only when useful. Any optional discovery support must respect the scope, constraints, expected outputs, budget and exit criteria, with outcomes incorporated into existing Change artifacts.

## Exit criteria

Keep stable requirement and AC identifiers and link requirements to observable, falsifiable criteria. Keep identifiers and private artifact references in private Change notes, with references from those notes to project artifacts. Use domain and external identifiers normally.

Set `Ready for Design` when the specification distinguishes the required behavior from current behavior, material requirements can be verified, and no blocking product decision or normative conflict remains. Otherwise retain or return to `Draft` and report the blocking issues. Material requirement revisions invalidate affected design, execution contract and evidence until their owners reconcile them. Report material decisions, unresolved issues and status.
