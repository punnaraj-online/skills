# Skill Repository Metadata Contract

## Purpose

Agent Skills standard metadata lives in `SKILL.md` YAML frontmatter. Repository-level lifecycle, provenance, and version information needs a separate record so a repository can be inspected without inferring identity from its name or README.

This repository uses two files:

- `skill-metadata.json` for a repository that is one executable skill.
- `repository-metadata.json` for a collection/corpus or other repository that is not itself one executable skill.

These JSON files are a Punnaraj extension, not part of the upstream Agent Skills specification.

## Single-skill metadata

Required fields:

- `schema_version` — metadata schema version.
- `repository_type` — `single-skill`.
- `skill_name` — canonical Agent Skills name.
- `version` — current controlled version.
- `version_source` — where the version came from.
- `description` — short repository/skill identity statement.
- `source_repository` — canonical GitHub `owner/repo`.
- `source_commit` — commit used as the normalization baseline.
- `provenance` — source family, upstream/source evidence, and supporting paths.
- `status` — controlled lifecycle state.
- `agent_skills_compatibility` — declared spec target and validation state.

## Version derivation

Use evidence in this order:

1. explicit existing version metadata (`VERSION`, manifest, release metadata),
2. explicit `SKILL.md` version metadata when repository-controlled,
3. Git tag/release,
4. documented controlled baseline,
5. `0.1.0` as a new normalization baseline.

When step 5 is used, set:

```json
"version_source": "normalization-baseline"
```

This must never be described as a historical release version.

## Evidence hierarchy

README is evidence, not authority by itself. Interpret identity/version from:

1. repository control files (`AGENT.md` / `AGENTS.md`) when present,
2. `SKILL.md` and explicit manifests,
3. README / architecture / provenance documentation,
4. tags/releases and commit history,
5. repository name only as a weak hint.

If sources disagree, preserve the disagreement and mark the repository `needs-review` or `blocked-conflict` rather than silently rewriting history.

## Classification

Repository classifications used by the central registry:

- `single-skill`
- `skill-collection`
- `skill-source`
- `false-positive`
- `empty-placeholder`
- `needs-review`

Normalization statuses:

- `normalized`
- `already-compliant`
- `source-only`
- `skipped-empty`
- `blocked-conflict`
- `needs-review`

## Preservation rule

Normalization does not delete, merge, rename, or archive source repositories. Historical material is preserved. Equivalent or duplicated skills are related in registry metadata rather than silently consolidated.
