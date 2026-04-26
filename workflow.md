# Workflow: WiseDev staged delivery with reviewer gates

## Overview

```mermaid
graph LR
  A[Leader: Pre-flight + Intake] --> B{Input scale OK?}
  B -- No --> C[Degraded Mode<br/>bind.md]
  B -- Yes --> D[Product Analyst]
  D --> E[Reviewer: Requirement Gate]
  E -- BLOCK --> D
  E -- PASS --> F[Solution Architect]
  E -- PASS --> G[API Designer]
  F --> H[Reviewer: Design/API Gate]
  G --> H
  H -- BLOCK --> F
  H -- BLOCK --> G
  H -- PASS --> I[UX Designer]
  I --> J[Frontend Engineer]
  J --> K[Reviewer: Delivery Gate]
  K --> L[Leader: WiseDev Delivery Report]
```

## Detailed Steps

### Step 0 — Pre-flight: dependency check

- **Executor**: `team_leader`
- **Input**: [dependencies.yaml](dependencies.yaml)
- **Action**: verify required local skills and tools, then report missing dependencies to the user.
- **Output**: dependency pre-flight result.
- **Serial / Parallel**: serial.
- **Quality gate**: every `required: true` dependency is present, or the user explicitly accepts degraded mode.

### Step 1 — Intake and dispatch plan

- **Executor**: `team_leader`
- **Input**: user goal, current workspace, existing artifacts, WiseDev suite conventions.
- **Action**: identify current WiseDev stage, target artifacts, responsible roles, accepted inputs, and blocked questions.
- **Output**: dispatch plan with owner, input artifact, output artifact, boundary, and completion standard for each role.
- **Serial / Parallel**: serial.
- **Quality gate**: dispatch plan contains all five assignment fields for every role; otherwise ask for missing context or run product intake only.

### Step 2 — Requirement baseline

- **Executor**: `product_analyst`
- **Input**: raw materials, user clarifications, prior context package, decision log, open questions.
- **Action**: produce or update context package, requirement brief, requirement specification, acceptance criteria, assumptions, and open questions.
- **Output**: Requirement Baseline.
- **Serial / Parallel**: serial.
- **Quality gate**: Requirement Baseline has business goal, actors, scope, scenarios, acceptance criteria, assumptions, and unresolved questions. Missing core scope returns to Step 1.

### Step 3 — Requirement review

- **Executor**: `reviewer`
- **Input**: Requirement Baseline and source materials.
- **Action**: check consistency, traceability, missing facts, invented scope, and readiness for downstream design.
- **Output**: Requirement Gate Review.
- **Serial / Parallel**: serial.
- **Quality gate**: verdict is one of `PASS`, `PASS_WITH_RISKS`, or `BLOCK`. `BLOCK` returns to Step 2.

### Step 4 — Design and API contract

- **Executor**: `solution_architect` and `api_designer`
- **Input**: accepted requirements, assumptions, gate review, shared templates.
- **Action**: architecture produces module/flow/data/state/permission constraints; API produces OpenAPI, examples, error model, and mock-ready boundaries.
- **Output**: Design Package and API Contract Package.
- **Serial / Parallel**: parallel only when Step 3 is not `BLOCK` and module/API boundaries are explicit.
- **Quality gate**: both packages cite requirement sources and mark assumptions; no new business rule may appear without an assumption or question.

### Step 5 — Design/API review

- **Executor**: `reviewer`
- **Input**: Requirement Baseline, Design Package, API Contract Package.
- **Action**: check cross-artifact consistency, requirement coverage, API/design alignment, and downstream readiness.
- **Output**: Design/API Gate Review.
- **Serial / Parallel**: serial.
- **Quality gate**: verdict is one of `PASS`, `PASS_WITH_RISKS`, or `BLOCK`. `BLOCK` returns to the owning role in Step 4.

### Step 6 — UX direction and prototype implementation

- **Executor**: `ux_designer`, then `frontend_engineer`
- **Input**: accepted requirements, design package, API contract, theme constraints, page inventory.
- **Action**: UX defines prototype plan and theme package; frontend implements Vue plus local mock prototype using the accepted slice.
- **Output**: Prototype Design Package and Vue Mock Prototype Package.
- **Serial / Parallel**: mostly serial; frontend may scaffold shell only after UX page inventory and API contract outline are accepted.
- **Quality gate**: implemented routes, mock data, and UI states map back to accepted pages and contract operations.

### Step 7 — Final delivery review

- **Executor**: `reviewer`
- **Input**: all current artifacts and role outputs.
- **Action**: verify final cross-stage traceability, completeness, consistency, boundary discipline, and known risks.
- **Output**: Delivery Gate Review.
- **Serial / Parallel**: serial.
- **Quality gate**: verdict is `PASS`, `PASS_WITH_RISKS`, or `BLOCK`; `BLOCK` prevents final acceptance.

### Step 8 — Final: emit WiseDev Delivery Report

- **Executor**: `team_leader`
- **Input**: all role outputs, gate reviews, unresolved contradictions, and missing artifacts.
- **Action**: integrate outputs without hiding contradictions; declare accepted artifacts, blocked artifacts, risks, and next actions.
- **Output**: WiseDev Delivery Report in the format below.

#### Final Report Format

```markdown
# WiseDev Delivery Report

## Summary
<1-3 sentence delivery overview>

## Accepted Artifacts
- <artifact> — <owner> — <evidence>

## Blockers
- <issue> — <artifact> — <owner> — <required action>

## Risks And Assumptions
- <risk or assumption> — <impact> — <next check>

## Contradictions
- <role A said ... / role B said ...> — <human or owner decision needed>

## Coverage Map
- Requirement: <covered / partial / missing>
- Design: <covered / partial / missing>
- API: <covered / partial / missing>
- UX: <covered / partial / missing>
- Prototype: <covered / partial / missing>

## Next Actions
- <owner> — <action> — <target artifact>
```

## Acceptance Criteria

- All dispatched roles returned outputs matching their `## Output Schema`.
- Every stage gate has a reviewer verdict and evidence reference.
- No downstream artifact introduces unmarked business scope that is absent from accepted requirements.
- Final report lists contradictions verbatim instead of silently merging them.
- Coverage Map identifies all missing or partial stages.
