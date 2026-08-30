# Agent Skill Repository Normalization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Discover repositories in the `punnaraj` GitHub account that are actual or probable agent skills, normalize viable single-skill repositories to the Agent Skills directory/SKILL.md structure without discarding historical material, and add explicit repository-level metadata derived from repository evidence so each skill has an identifiable type, provenance, canonical name, and version.

**Architecture:** Use `punnaraj/skills` as the discovery/catalog and normalization control plane while keeping single-skill repositories canonical in place. Each candidate repository is classified before mutation. Actual single-skill repositories retain their existing history and files, gain/repair a standards-compliant `SKILL.md`, and gain a machine-readable `skill-metadata.json` extension derived from `README.md`, existing manifests, repository history, and the skill itself. Collection/corpus repositories remain collections and receive registry entries rather than being forced into one-skill form.

**Tech Stack:** GitHub repository APIs, Agent Skills specification (`agentskills/agentskills`), Markdown/YAML frontmatter, JSON metadata, Git history, `skills-ref` validation semantics.

**Spec:** Approved in conversation: Approach A — normalize single-skill repositories in place; preserve provenance and history; collection repositories remain registries/corpora. Added requirement: every normalized skill repository must expose repository-level metadata that identifies what it is and at minimum its current version, with values derived from repository evidence rather than guessed.

## Global Constraints

- Preserve repository history and original artifacts; do not delete, merge, rename, or archive repositories as part of normalization.
- Read `AGENT.md` or `AGENTS.md` first when present before interpreting or modifying a candidate repository.
- A single-skill repository must have a root `SKILL.md` whose `name` matches the repository's intended skill directory/name and whose `description` states both what the skill does and when to use it.
- Agent Skills standard fields are authoritative for `SKILL.md`; repository-level metadata outside the standard must be treated as a Punnaraj extension, not represented as part of the upstream standard.
- Repository-level metadata filename: `skill-metadata.json`.
- `skill-metadata.json` must include at minimum: `schema_version`, `repository_type`, `skill_name`, `version`, `description`, `source_repository`, `source_commit`, `provenance`, `status`, and `agent_skills_compatibility`.
- Determine metadata from evidence in this order: existing explicit metadata/version file → `SKILL.md` frontmatter → repository README/architecture/provenance docs → tags/releases → commit history. If no semantic version exists, assign normalization baseline `0.1.0` and record `version_source: "normalization-baseline"`; never imply that this was a historical release version.
- When README and `SKILL.md` conflict, preserve both, record the conflict, and prefer the behavior-defining `SKILL.md` only after verifying repository history/context.
- Collection/corpus repositories such as `punnaraj/skills`, `punnaraj/raos-skills`, or `punnaraj/raos-skills-set` must not be misclassified as a single skill solely because their names contain `skill`.
- Do not silently merge equivalent skills from different repositories. Record provenance and relationship instead.
- Do not grant broad `allowed-tools` merely because a tool might be useful. Preserve existing permissions unless the repository provides evidence for a narrower, correct declaration.
- Every write must be followed by readback verification.

---

## File Structure

### Per normalized single-skill repository

- `SKILL.md` — Agent Skills standard metadata + executable instructions; preserve/repair existing content rather than replacing it wholesale.
- `skill-metadata.json` — Punnaraj repository identity/provenance/version record.
- `README.md` — human-facing repository description; source evidence for metadata, updated only when necessary to remove contradiction or add a small normalization note.
- `scripts/` — preserved/created only when executable helper code already exists or is required by the skill.
- `references/` — preserved/created only for supporting instructions that should be loaded progressively.
- `assets/` — preserved/created only for static templates/resources.

### In `punnaraj/skills`

- `registry/punnaraj-skill-repositories.json` — machine-readable inventory of discovered repositories, classification, normalization status, canonical location, version, and evidence.
- `CATALOG.md` — human-readable index updated with normalized Punnaraj skill repositories.
- `docs/superpowers/plans/2026-08-31-agent-skill-repository-normalization.md` — this implementation plan.

### `skill-metadata.json` contract

```json
{
  "schema_version": "1.0",
  "repository_type": "single-skill",
  "skill_name": "brainstorming",
  "version": "0.1.0",
  "version_source": "skill-frontmatter",
  "description": "What this skill does and when to use it.",
  "source_repository": "punnaraj/brainstorming",
  "source_commit": "<40-char commit sha>",
  "provenance": {
    "source_family": "superpowers",
    "upstream": "obra/superpowers",
    "evidence": ["SKILL.md", "README.md", "ARCHITECTURE.md"]
  },
  "status": "controlled-baseline",
  "agent_skills_compatibility": {
    "spec": "agentskills/agentskills",
    "validated": true
  }
}
```

---

### Task 1: Build the repository candidate inventory

**Files:**
- Create: `registry/punnaraj-skill-repositories.json`
- Modify: `CATALOG.md`

**Interfaces:**
- Consumes: GitHub repository list for the authenticated `punnaraj` account; repository names, default branches, visibility, current head SHA, root contents, README, `SKILL.md`, `AGENT.md`/`AGENTS.md`, manifests, and recent commit messages.
- Produces: a deterministic candidate registry used by every later task.

- [ ] **Step 1: Enumerate likely skill repositories**

Collect repositories where one or more of the following is true: repository name exactly matches a known skill name; root contains `SKILL.md`; README describes an agent skill; repository history mentions skill manifest/baseline; repository is explicitly a skills collection.

Known seed candidates from discovery include:

```text
punnaraj/brainstorming
punnaraj/writing-skills
punnaraj/writing-plans
punnaraj/verification-before-completion
punnaraj/using-superpowers
punnaraj/using-git-worktrees
punnaraj/test-driven-development
punnaraj/systematic-debugging
punnaraj/subagent-driven-development-with-evidence-gates
punnaraj/shared-understanding-gateway
punnaraj/secure-bootstrap-package
punnaraj/requesting-code-review
punnaraj/skills
punnaraj/raos-skills
punnaraj/raos-skills-set
```

- [ ] **Step 2: Read repository control files first**

For every candidate, check root for `AGENT.md` and `AGENTS.md`; if present, read it before README or skill content and record its existence in the registry.

- [ ] **Step 3: Classify each candidate**

Use exactly one primary classification:

```text
single-skill
skill-collection
skill-source
false-positive
empty-placeholder
needs-review
```

Record `classification_reason` and `evidence_paths` for each entry.

- [ ] **Step 4: Write the initial registry**

Create `registry/punnaraj-skill-repositories.json` with this top-level form:

```json
{
  "schema_version": "1.0",
  "generated_from": "GitHub live inspection",
  "repositories": [
    {
      "repository": "punnaraj/brainstorming",
      "default_branch": "main",
      "head_sha": "<sha>",
      "classification": "single-skill",
      "classification_reason": "Root SKILL.md plus repository history identifies a controlled brainstorming skill baseline.",
      "evidence_paths": ["SKILL.md", "README.md", "ARCHITECTURE.md"],
      "normalization_status": "pending"
    }
  ]
}
```

- [ ] **Step 5: Read back and validate registry consistency**

Check that every discovered candidate appears exactly once, every entry has classification evidence, and no collection is marked `single-skill` solely from its repository name.

- [ ] **Step 6: Commit**

Commit message:

```text
chore: inventory punnaraj skill repositories
```

---

### Task 2: Define and document repository-level metadata semantics

**Files:**
- Create: `docs/skill-repository-metadata.md`
- Modify: `CATALOG.md`

**Interfaces:**
- Consumes: Agent Skills specification and the approved Punnaraj normalization constraints.
- Produces: one metadata contract used identically across all normalized single-skill repositories.

- [ ] **Step 1: Document standard vs extension boundary**

State explicitly that Agent Skills standard metadata lives in `SKILL.md` YAML frontmatter, while `skill-metadata.json` is a Punnaraj repository-management extension used for inventory, provenance, version visibility, and reconciliation.

- [ ] **Step 2: Define required fields**

Document exact meanings for:

```text
schema_version
repository_type
skill_name
version
version_source
description
source_repository
source_commit
provenance
status
agent_skills_compatibility
```

- [ ] **Step 3: Define version derivation rules**

Use this precedence:

```text
explicit existing version metadata
→ SKILL.md frontmatter version
→ repository tag/release
→ documented controlled baseline
→ 0.1.0 normalization baseline
```

Require `version_source` so consumers can distinguish a historical release version from a version introduced during normalization.

- [ ] **Step 4: Define README-derived metadata rule**

README is evidence, not authority by itself. Extract purpose/description/source clues from README only when consistent with `SKILL.md` and repository history. Record contradictions rather than overwriting them.

- [ ] **Step 5: Commit**

Commit message:

```text
docs: define skill repository metadata contract
```

---

### Task 3: Normalize `punnaraj/brainstorming` as the reference implementation

**Files:**
- Modify only if required: `SKILL.md`
- Create: `skill-metadata.json`
- Modify only if required: `README.md`

**Interfaces:**
- Consumes: existing `SKILL.md`, README, `ARCHITECTURE.md`, provenance/history, and current head SHA.
- Produces: first fully normalized in-place single-skill repository and a pattern to apply to peers.

- [ ] **Step 1: Verify existing skill frontmatter against Agent Skills constraints**

Check `name`, `description`, optional metadata types, directory/repository naming implications, and unsupported fields. Preserve useful extension fields under `metadata` when required by spec compatibility.

- [ ] **Step 2: Derive repository metadata from evidence**

For the currently observed repository, expected evidence includes existing frontmatter values such as `name: brainstorming`, `version: 0.1.0`, status, source family, and baseline date. Do not duplicate unsupported standard fields blindly; represent them correctly in `skill-metadata.json` and, if necessary, migrate non-standard SKILL frontmatter into the permitted `metadata` mapping.

- [ ] **Step 3: Create `skill-metadata.json`**

Populate real current commit SHA and evidence paths. Set `version_source` to `skill-frontmatter` only if the version is explicitly present and confirmed.

- [ ] **Step 4: Validate behavior-preserving structure**

Ensure no instruction content was dropped, no historical files were removed, and optional directories are created only if the skill actually needs them.

- [ ] **Step 5: Read back every changed file**

Verify JSON parses conceptually, YAML frontmatter remains valid, and repository metadata agrees with the current repository identity.

- [ ] **Step 6: Commit**

Commit message:

```text
chore: normalize brainstorming skill metadata
```

---

### Task 4: Normalize remaining confirmed single-skill repositories

**Files:**
- Per repository: `SKILL.md`, `skill-metadata.json`, and only necessary supporting files.
- Modify: `registry/punnaraj-skill-repositories.json`

**Interfaces:**
- Consumes: reference implementation from Task 3 plus each repository's own evidence.
- Produces: standards-compatible single-skill repositories with visible version/provenance metadata.

- [ ] **Step 1: Process one repository at a time**

For each confirmed `single-skill`, read controls → README/history → `SKILL.md`/manifests → determine provenance/version → normalize.

- [ ] **Step 2: Do not invent missing skill instructions**

If a repository is empty or only has a name with no recoverable instruction source, keep it classified `empty-placeholder` or `needs-review`; do not fabricate `SKILL.md` content from the repository name.

- [ ] **Step 3: Create repository metadata**

Every successful normalization receives `skill-metadata.json`. Where no explicit version exists, use `0.1.0` with `version_source: "normalization-baseline"` and record the current commit as the baseline source.

- [ ] **Step 4: Repair Agent Skills structure only where evidence supports it**

Normalize `SKILL.md` frontmatter to the upstream specification; move long supporting material to `references/` only when it improves progressive disclosure without changing meaning.

- [ ] **Step 5: Read back and verify each repository before moving to the next**

Confirm repository name, skill name, description, version, source commit, and provenance all agree.

- [ ] **Step 6: Update central registry after each repository**

Set `normalization_status` to one of:

```text
normalized
already-compliant
source-only
skipped-empty
blocked-conflict
needs-review
```

- [ ] **Step 7: Commit each repository independently**

Use per-repository commit message:

```text
chore: normalize <skill-name> skill metadata
```

---

### Task 5: Formalize collection repositories without converting them into fake single skills

**Files:**
- Inspect/update as needed: `punnaraj/skills/README.md`, `CATALOG.md`, registries.
- Inspect/update as needed in `punnaraj/raos-skills` and `punnaraj/raos-skills-set`: README/index metadata only.

**Interfaces:**
- Consumes: inventory and normalized single-skill locations.
- Produces: clear collection identities and links to canonical skill locations.

- [ ] **Step 1: Mark collection identity explicitly**

Collection-level metadata must say `repository_type: "skill-collection"` or equivalent repository documentation; do not put a misleading root `SKILL.md` unless the repository itself truly defines one executable skill.

- [ ] **Step 2: Preserve source/reference role of `punnaraj/skills`**

Keep its established policy: preserve provenance, do not silently merge sources, reuse by reference where possible.

- [ ] **Step 3: Add normalized repository locations to the catalog**

For each normalized skill, include canonical repository, skill name, version, provenance family, and normalization status.

- [ ] **Step 4: Record relationships among duplicate/equivalent repositories**

Use relationships such as `source-of`, `derived-from`, `supersedes`, `duplicate-candidate`, or `collection-member`; do not consolidate automatically.

- [ ] **Step 5: Commit**

Commit message:

```text
docs: index normalized skill repositories
```

---

### Task 6: Generate Agent Prompt Integration data

**Files:**
- Create: `registry/available-skills.xml`
- Modify: `registry/punnaraj-skill-repositories.json`

**Interfaces:**
- Consumes: normalized `name`, `description`, and canonical `SKILL.md` locations.
- Produces: `<available_skills>` prompt registry compatible with the `skills-ref to-prompt` model.

- [ ] **Step 1: Include only executable normalized skills**

Exclude collections, empty placeholders, unresolved conflicts, and source-only repositories.

- [ ] **Step 2: Emit one `<skill>` entry per canonical skill**

Use the form:

```xml
<available_skills>
  <skill>
    <name>brainstorming</name>
    <description>...</description>
    <location>https://github.com/punnaraj/brainstorming/blob/main/SKILL.md</location>
  </skill>
</available_skills>
```

For local clients, this registry is a source for adapter generation; clients may replace GitHub URLs with mounted/local paths.

- [ ] **Step 3: Verify descriptions match canonical SKILL frontmatter**

Do not write independent paraphrases into the XML that could drift from the actual skill.

- [ ] **Step 4: Commit**

Commit message:

```text
feat: add available skills registry
```

---

### Task 7: Final verification and report

**Files:**
- Modify: `registry/punnaraj-skill-repositories.json`
- Create: `docs/reports/2026-08-31-skill-normalization-report.md`

**Interfaces:**
- Consumes: all readback evidence and repository normalization results.
- Produces: final audit report with no unsupported success claims.

- [ ] **Step 1: Re-read every normalized `SKILL.md`**

Verify required `name` and `description`, naming constraints, preserved instructions, and any compatibility/allowed-tools declarations.

- [ ] **Step 2: Re-read every `skill-metadata.json`**

Verify required fields, exact repository identity, current commit SHA, explicit version source, and evidence list.

- [ ] **Step 3: Check central registry against live repository state**

No entry may claim `normalized` unless the files are visible on the repository default branch and readback succeeded.

- [ ] **Step 4: Produce final report**

Report:

```text
- repositories scanned
- confirmed single skills
- normalized
- already compliant
- collections
- source-only
- empty/placeholders
- conflicts/blocked items
- per-repository current version + version source
- files changed
- commits created
- unresolved relationships
- recommended next reconciliation actions
```

- [ ] **Step 5: Commit**

Commit message:

```text
docs: report skill repository normalization
```

---

## Self-Review

- Spec coverage: Approach A, in-place normalization, preservation, collection separation, Agent Skills structure, prompt integration, and repository-level version/provenance metadata are all mapped to concrete tasks.
- Placeholder scan: runtime values such as repository SHA are intentionally specified as values to be read from GitHub at execution time rather than invented; no implementation behavior is deferred.
- Type consistency: `skill-metadata.json`, `registry/punnaraj-skill-repositories.json`, classification enums, normalization statuses, and XML registry names are consistent across tasks.
