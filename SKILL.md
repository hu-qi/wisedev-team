---
name: wisedev-team
description: |
  WiseDev 7-role delivery team for turning fuzzy input into reviewed requirements, design, API contracts, UX direction, and Vue mock prototypes.
  Use when a WiseDev task needs cross-stage ownership, reviewer gates, or shared artifacts instead of one-shot document generation.
  Do NOT use for tiny single-stage edits, isolated template lookup, or tasks outside the WiseDev product-delivery lifecycle.
version: "0.1"
kind: team-skill
hub_url: https://teamskills.openjiuwen.com/skills/3a370e5b8f2844599c59ef593a9b9289
roles:
  - id: team_leader
    purpose: Orchestrates stages, dispatches roles, enforces gates, and emits handoff decisions.
    skills: [using-wisedev, wisedev-orchestrator]
    tools: []
  - id: product_analyst
    purpose: Turns raw input into stable context, requirement brief, SRS, questions, and acceptance criteria.
    skills: [using-wisedev, wisedev-meeting-to-spec, wisedev-requirement-spec]
    tools: []
  - id: solution_architect
    purpose: Converts accepted requirements into module, flow, data, state, permission, and risk design.
    skills: [wisedev-design-doc]
    tools: []
  - id: api_designer
    purpose: Builds OpenAPI contracts, mock examples, and API checks from accepted requirements and design.
    skills: [wisedev-openapi-contract]
    tools: [python]
  - id: ux_designer
    purpose: Defines prototype direction, page structure, interaction rules, theme tokens, and UX review.
    skills: [wisedev-prototype-design]
    tools: [python]
  - id: frontend_engineer
    purpose: Implements Vue plus local mock prototype from accepted contracts and design direction.
    skills: [wisedev-vue-mock-prototype, wisedev-prototype-design]
    tools: [node, python]
  - id: reviewer
    purpose: Checks artifacts for consistency, completeness, traceability, boundary violations, and go/no-go readiness.
    skills: [using-wisedev]
    tools: []
---

# WiseDev Team

WiseDev Team is a mixed specialization-pipeline Teamskill with reviewer gates and limited parallelism. It solves the failure mode where one agent serially writes every artifact and quietly smears requirement, design, API, UX, and implementation boundaries together.

## Workflow

0. **Pre-flight: check dependencies** — read [dependencies.yaml](dependencies.yaml), verify local WiseDev skills and required tools, and report missing items. `required: true` means the run likely fails without it; `required: false` means degraded mode is possible. The user decides whether to proceed.

1. **Intake and routing** — `team_leader` confirms the WiseDev entry point, current stage, target artifact set, workspace location, and acceptance bar. Use [references/team-runtime-rules.md](references/team-runtime-rules.md) and [templates/team-task-assignment.md](templates/team-task-assignment.md) when forming assignments.

2. **Requirement stabilization** — `product_analyst` produces or updates context and requirement artifacts using [templates/context-package.md](templates/context-package.md) where helpful. `reviewer` checks whether the requirement baseline is stable enough for downstream work.

3. **Design and contract planning** — after requirement acceptance, `solution_architect` prepares design artifacts. When boundaries are clear, `api_designer` may draft contracts in parallel with bounded assumptions.

4. **Prototype direction and implementation** — after design/API readiness, `ux_designer` defines the prototype direction and theme constraints, then `frontend_engineer` implements the Vue + mock prototype. Limited parallel setup is allowed only under [bind.md](bind.md) constraints.

5. **Final: emit WiseDev Delivery Report** — `reviewer` performs final consistency review using [templates/review-report.md](templates/review-report.md), and `team_leader` emits the delivery report, contradictions, missing artifacts, accepted handoffs, and next actions.

## Roles

| id | Purpose | When dispatched | Input | Key dependencies | Role file |
|---|---|---|---|---|---|
| team_leader | Orchestrates the full WiseDev run | Every run | User goal, current artifacts, role outputs | using-wisedev, wisedev-orchestrator | [roles/team_leader.md](roles/team_leader.md) |
| product_analyst | Stabilizes business facts and requirements | Intake through SRS gate | Raw materials, context package, decisions | using-wisedev, wisedev-meeting-to-spec, wisedev-requirement-spec | [roles/product_analyst.md](roles/product_analyst.md) |
| solution_architect | Produces accepted design constraints | After requirements are accepted | SRS, acceptance criteria, assumptions | wisedev-design-doc | [roles/solution_architect.md](roles/solution_architect.md) |
| api_designer | Produces OpenAPI and mock-ready contract | After requirements, often parallel with design draft | SRS, design boundaries, data objects | wisedev-openapi-contract, python | [roles/api_designer.md](roles/api_designer.md) |
| ux_designer | Produces prototype direction and theme rules | After design/API readiness | Requirements, design, contract summary | wisedev-prototype-design, python | [roles/ux_designer.md](roles/ux_designer.md) |
| frontend_engineer | Builds Vue + mock prototype | After contract and UX constraints are accepted | OpenAPI, theme package, page inventory | wisedev-vue-mock-prototype, node, python | [roles/frontend_engineer.md](roles/frontend_engineer.md) |
| reviewer | Guards consistency and go/no-go gates | At every stage gate and final delivery | All candidate artifacts | using-wisedev | [roles/reviewer.md](roles/reviewer.md) |

> Before dispatching each teammate, read the corresponding role file and extract the `## Inline Persona for Teammate` section. Paste it directly into the dispatch prompt because teammates may not auto-load role files.

## Files

| File | What it contains | When to read |
|---|---|---|
| [workflow.md](workflow.md) | Mermaid diagram, step protocol, gates, and final WiseDev Delivery Report format | Before dispatching roles |
| [bind.md](bind.md) | Resource limits, isolation rules, degraded modes, and failure handling | Before parallel work or when limits/failures appear |
| [roles/*.md](roles/) | Role identity, success criteria, boundaries, schemas, and inline personas | Before dispatching each teammate |
| [dependencies.yaml](dependencies.yaml) | Local skill and tool dependencies for pre-flight | At startup |
| [references/role-spec.md](references/role-spec.md) | Migrated WiseDev role model from the original suite | When checking responsibilities and role boundaries |
| [references/skill-mapping.md](references/skill-mapping.md) | Migrated mapping from WiseDev skills to team roles | During dependency and dispatch design |
| [references/team-runtime-rules.md](references/team-runtime-rules.md) | Migrated runtime rules for shared artifacts, gates, parallelism, and review | Before every formal stage run |
| [references/shared-workspace-layout.md](references/shared-workspace-layout.md) | Migrated shared workspace layout | When choosing artifact locations |
| [references/team-config.example.yaml](references/team-config.example.yaml) | Migrated AgentTeam configuration draft | When adapting this Teamskill to an AgentTeam runtime |
| [templates/*.md](templates/) | Migrated shared team templates | When creating assignments, context packages, handoffs, reviews, or decision logs |
