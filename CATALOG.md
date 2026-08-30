# Skill Corpus Catalog

Human-readable index of collected skill sources and the functional patterns they expose.

## BytePlus arkcli corpus

Source owner/product: `arkcli` / `arkcli-bp`

### FOUNDATION

| Skill | Primary role | Reusable pattern |
|---|---|---|
| `arkcli-shared` | Common execution contract | shared gates, structured output, common flags, retry/confirmation rules |
| `arkcli-auth` | Authentication and identity | auth status gate, login modes, identity resolution |
| `arkcli-profile` | Account/profile selection | explicit profile context, default selection, key handling |
| `arkcli-config` | Local configuration | config initialization, profile binding, environment separation |

### OBSERVE

| Skill | Primary role | Reusable pattern |
|---|---|---|
| `arkcli-doctor` | Diagnostics router | resource-first diagnosis, evidence-first interpretation, no blind retry |
| `arkcli-models` | Model inventory and selection | catalog lookup, scenario routing, exact-ID resolution |
| `arkcli-resources` | Resource inventory | discover before mutate |
| `arkcli-usage` | Usage observation | structured consumption/account telemetry |
| `arkcli-pricing` | Price discovery | cost-before-action reasoning |

### DISCOVERY / DECIDE

| Skill | Primary role | Reusable pattern |
|---|---|---|
| `arkcli-api-explorer` | Raw API discovery | escalate to low-level API only when product commands do not cover intent |
| `arkcli-understand` | Capability understanding | intent decomposition and sub-skill routing |
| `arkcli-helper` | Guided command help | contextual helper/router |
| `arkcli-onboard` | Readiness and onboarding | prerequisite discovery and guided setup |

### ACT

| Skill | Primary role | Reusable pattern |
|---|---|---|
| `arkcli-deploy` | Deployment | controlled deploy path and readback |
| `arkcli-infer-endpoint` | Endpoint lifecycle | create/start/stop/update/delete with explicit state |
| `arkcli-custommodel` | Custom model lifecycle | upload, quantize, version, update, delete |
| `arkcli-train-finetune` | Training/fine-tuning | create → monitor → export/deploy lifecycle |
| `arkcli-gen` | Media generation | generation workflow and stream handling |

### ORCHESTRATE

| Skill | Primary role | Reusable pattern |
|---|---|---|
| `arkcli-agent` | Managed agent lifecycle | agent/session/tool/skill/MCP composition, readback, pagination, long-running workflow rules |
| `arkcli-chat` | Responses/chat interaction | stream/event handling, tools, caching/thinking behavior |
| `arkcli-connect` | Connection workflow | external connection setup and validation |

### GOVERN

| Skill | Primary role | Reusable pattern |
|---|---|---|
| `arkcli-iam` | Identity and access management | explicit permission/resource identity |
| `arkcli-billing` | Billing visibility | account/billing evidence |
| `arkcli-plans` | Plans, seats, model entitlements | entitlement, seat assignment, API-key rotation boundaries |

## Cross-cutting patterns already visible

1. **Shared contract before leaf skill** — leaf workflows inherit common behavior instead of restating everything.
2. **Intent router before command** — identify the resource and requested action before selecting a tool path.
3. **Read before write** — discover current state and exact IDs before mutation.
4. **Structured output for agents** — JSON/typed fields are preferred over prose parsing.
5. **Readback after mutation** — successful writes are verified by fetching the resulting resource.
6. **Explicit destructive boundary** — delete and other irreversible operations require confirmation.
7. **No blind retry** — auth, validation, entitlement, permission, and payment failures are not retried as transient errors.
8. **Bounded retry for transient failure** — network, 429, and 5xx paths use controlled retry.
9. **Resume rather than duplicate** — long-running operations continue from IDs/cursors instead of sending the original mutation again.
10. **Source integrity** — managed skill hashes make drift/version observation deterministic.

## Candidate generic RAOS primitives

```text
identity-resolver
auth-gate
shared-execution-contract
intent-classifier
resource-router
diagnostic-router
inventory-reader
cost-observer
mutation-gate
confirmation-gate
readback-verifier
retry-policy
pagination-runner
long-running-operation-resumer
provenance-recorder
integrity-checker
version-observer
agent-lifecycle-controller
mcp-credential-controller
```

These names are candidates only. Source skills remain unchanged until an explicit distillation pass decides which patterns deserve independent implementation.

## Punnaraj normalized skill repositories

Normalization target: Agent Skills `SKILL.md` structure plus explicit repository-level version/provenance metadata. Canonical machine-readable inventory: `registry/punnaraj-skill-repositories.json`.

| Repository / skill | Version | Version source | Status |
|---|---:|---|---|
| `punnaraj/brainstorming` | 0.1.0 | existing controlled baseline | normalized |
| `punnaraj/verification-before-completion` | 0.1.0 | normalization baseline | normalized |
| `punnaraj/using-superpowers` | 0.1.0 | normalization baseline | normalized |
| `punnaraj/writing-plans` | 0.1.0 | normalization baseline | normalized |
| `punnaraj/using-git-worktrees` | 0.1.0 | normalization baseline | normalized |
| `punnaraj/test-driven-development` | 0.1.0 | normalization baseline | normalized |
| `punnaraj/systematic-debugging` | 0.1.0 | normalization baseline | normalized |
| `punnaraj/requesting-code-review` | 0.1.0 | normalization baseline | normalized |
| `punnaraj/shared-understanding-gateway` | 0.1.0 | normalization baseline | normalized |

### Collections / unresolved candidates

| Repository | Classification | Disposition |
|---|---|---|
| `punnaraj/skills` | skill collection / corpus | retained as collection; not forced into one root skill |
| `punnaraj/writing-skills` | needs review | minimal README only; reconcile before assigning canonical executable identity |
| `punnaraj/secure-bootstrap-package` | needs review | source references missing support files; avoid publishing broken package |
| `punnaraj/subagent-driven-development-with-evidence-gates` | needs review | repository name diverges from installed skill identity |
| `punnaraj/raos-skills` | empty placeholder | skipped; no behavior fabricated |
| `punnaraj/raos-skills-set` | empty placeholder | skipped; no behavior fabricated |

The prompt-integration projection for executable normalized skills is stored in `registry/available-skills.xml`.
