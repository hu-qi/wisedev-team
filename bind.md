# Execution Guardrails

## Resource Constraints

| Item | Limit | Reason |
|---|---|---|
| `max_parallel_teammates` | 3 | Supports bounded design/API/UX preparation without turning the pipeline into free-for-all parallelism. |
| `total_wall_clock_budget` | 45 min | One full WiseDev pass may touch several artifacts; longer work should be split into stage runs. |
| `total_token_budget` | 260k tokens | Keeps all role work, reviewer gates, and final integration inside a single manageable run. |
| `per_role_token_budget` | 45k tokens | Prevents any one role from consuming the shared context budget. |
| `reviewer_gate_budget` | 20k tokens per gate | Keeps review focused on evidence and go/no-go judgment. |

## Behavioral Constraints

- **Leader-as-orchestrator only**: `team_leader` dispatches, integrates, and decides gates; it does not quietly write every formal artifact itself.
- **Shared artifacts are the source of truth**: stage conclusions must land in files or explicitly named artifacts. Chat-only reasoning is not an accepted handoff.
- **Stage boundary discipline**: downstream roles may annotate upstream gaps, but may not rewrite upstream facts to unblock themselves.
- **Reviewer independence**: `reviewer` must not see a role's private draft instructions before reviewing the artifact; it reviews deliverables and evidence, not intentions.
- **Contradiction handling**: when roles disagree, `team_leader` surfaces the contradiction in the final report and names the affected artifacts. The user or owning role resolves it.
- **No unauthorized live-system changes**: prototype and script execution may create local artifacts only in the user-approved workspace.

## Failure Handling

### (a) Teammate failure

| Failure mode | Response |
|---|---|
| Teammate timeout | Retry once. On a second timeout, mark that role as `[ROLE MISSING - timeout]` and continue only if the missing role is not on the critical path. |
| Malformed teammate output | Re-dispatch once with the role schema inlined. On a second malformed output, mark `[ROLE MISSING - malformed output]` and ask `reviewer` to assess whether the gate can stand. |
| Role crosses its boundary | `reviewer` records the boundary violation. `team_leader` either re-dispatches the role with a narrowed assignment or sends the artifact back to the proper owning role. |
| Required skill missing | Stop at pre-flight unless the user explicitly chooses degraded mode; record the missing skill in every affected gate. |

### (b) Input over-scale degradation

| Trigger condition | Degraded mode |
|---|---|
| Raw input exceeds 80k tokens or 20 source files | Run only `team_leader` and `product_analyst` first to create a context index, then restart stage work from the indexed baseline. |
| More than 6 major business modules are requested in one run | Split by module and run the team per module, then add a separate integration review. |
| OpenAPI surface exceeds 60 operations | `api_designer` produces contract outline and priority operations first; full YAML is deferred to a follow-up run. |
| Prototype scope exceeds 12 pages | `ux_designer` creates page inventory and top 5 priority pages; `frontend_engineer` implements only the accepted slice. |
| 50% or more roles are missing or inconclusive | Emit `FAILED: insufficient role coverage` with partial outputs and stop downstream progression. |

### Escalation rules

- If `reviewer` returns `BLOCK`, no downstream role may create formal successor artifacts until the blocker is fixed or explicitly waived by the user.
- If `total_wall_clock_budget` is exceeded, stop new dispatches and emit an `INCOMPLETE: budget exceeded` report.
- If `total_token_budget` is exceeded, preserve completed role outputs, skip optional enhancements, and emit an `INCOMPLETE: token budget exceeded` report.
