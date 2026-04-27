# WiseDev Team

`wisedev-team` is a Teamskill for running WiseDev as a multi-role product delivery team. It coordinates seven roles across requirements, design, API contract, UX direction, Vue mock prototype implementation, and independent review gates.

- **TeamSKillsHub**: https://teamskills.openjiuwen.com/skills/3a370e5b8f2844599c59ef593a9b9289

This repository is intended to be used together with the local `wisedev-suite` skills named in [dependencies.yaml](dependencies.yaml).

## What This Team Does

- Turns fuzzy business input into traceable WiseDev delivery artifacts.
- Keeps stage ownership explicit instead of letting one agent blur all responsibilities.
- Uses reviewer gates before downstream handoff.
- Preserves shared artifacts as the source of truth.
- Supports limited parallel work only when upstream facts are stable.

Use this team when a WiseDev task needs cross-stage coordination, not for tiny one-off edits or isolated template lookups.

## Roles

| Role | Responsibility |
|---|---|
| `team_leader` | Routes the task, dispatches roles, enforces gates, and emits delivery decisions. |
| `product_analyst` | Stabilizes context, scope, requirements, assumptions, and acceptance criteria. |
| `solution_architect` | Produces design constraints, module boundaries, flows, data, state, permissions, and risks. |
| `api_designer` | Produces OpenAPI contracts, schemas, examples, errors, and mock-ready boundaries. |
| `ux_designer` | Produces prototype direction, page inventory, interaction rules, theme tokens, and critique. |
| `frontend_engineer` | Builds the accepted Vue + local mock prototype slice. |
| `reviewer` | Checks consistency, completeness, traceability, role boundaries, and go/no-go readiness. |

Each role has a self-contained persona and output schema under [roles/](roles/).

## Directory Layout

```text
.
├── SKILL.md
├── workflow.md
├── bind.md
├── dependencies.yaml
├── roles/
├── references/
└── templates/
```

- [SKILL.md](SKILL.md): Teamskill entry, frontmatter, role list, and runtime overview.
- [workflow.md](workflow.md): Mermaid workflow, detailed gates, and final report format.
- [bind.md](bind.md): resource limits, behavioral constraints, degraded modes, and failure handling.
- [dependencies.yaml](dependencies.yaml): required local WiseDev skills and tools.
- [references/](references/): migrated WiseDev AgentTeam role/runtime/config reference material.
- [templates/](templates/): migrated shared team templates for assignments, handoffs, reviews, and logs.

## Migrated From WiseDev Suite

The following materials were copied from the original WiseDev AgentTeam design and normalized for this standalone Teamskill:

- `references/role-spec.md`
- `references/skill-mapping.md`
- `references/team-runtime-rules.md`
- `references/shared-workspace-layout.md`
- `references/team-config.example.yaml`
- `templates/*.md`

Paths inside this project are intentionally relative, so the Teamskill can be moved or installed without rewriting local absolute paths.

## Basic Run Protocol

1. Read [dependencies.yaml](dependencies.yaml) and report missing required skills or tools.
2. Use `team_leader` to create a dispatch plan with owner, input, output, boundary, and completion standard.
3. Run `product_analyst` first unless an accepted requirement baseline already exists.
4. Dispatch downstream roles only after `reviewer` accepts the relevant gate.
5. Use [workflow.md](workflow.md) for the complete gate sequence and final report format.
6. Apply [bind.md](bind.md) whenever inputs are too large, roles fail, or parallel work is considered.

## Validation

Validate the Teamskill with Teamskill Creator:

```bash
python path/to/teamskill-creator_1.0.0/scripts/validate_teamskill.py .
```

Expected result:

```text
[PASS] 0 warning(s), 0 error(s).
```

If your default Python does not include PyYAML, run the validator from a Python environment that has `yaml` installed.
