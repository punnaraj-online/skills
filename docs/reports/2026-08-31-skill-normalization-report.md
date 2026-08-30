# Punnaraj Skill Repository Normalization Report

Date: 2026-08-31

## Objective

Inspect GitHub repositories that appear to represent agent skills, distinguish executable skills from collections/placeholders, normalize viable single-skill repositories to the Agent Skills `SKILL.md` structure, and add explicit repository-level metadata so identity, version, provenance, and status are inspectable without guessing from repository names.

## Reference standard

Normalization follows the public `agentskills/agentskills` specification:

- a skill is a directory/repository containing at minimum `SKILL.md`;
- `SKILL.md` requires YAML frontmatter with `name` and `description`;
- optional support directories include `scripts/`, `references/`, and `assets/`;
- repository-specific lifecycle/version/provenance metadata is kept outside the upstream standard in Punnaraj metadata files.

The `skills-ref` reference tool documents `validate`, `read-properties`, and `to-prompt` generation for `<available_skills>` prompt integration.

## Repository metadata model introduced

Single-skill repositories receive `skill-metadata.json` with:

- schema version
- repository type
- canonical skill name
- current controlled version
- version source
- description
- source repository
- normalization/source commit
- provenance evidence
- lifecycle status
- Agent Skills compatibility declaration

Collection repositories use `repository-metadata.json` rather than pretending to be one executable skill.

Version precedence:

1. explicit existing version metadata;
2. existing controlled skill/manifest version;
3. Git release/tag;
4. documented baseline;
5. `0.1.0` normalization baseline.

A normalization baseline is explicitly labeled as such and is not represented as a historical release.

## Discovery result

15 candidate repositories were classified in `registry/punnaraj-skill-repositories.json`.

### Normalized executable skills — 9

| Repository | Version | Version source | Key result |
|---|---:|---|---|
| `punnaraj/brainstorming` | 0.1.0 | existing controlled baseline | Existing controlled skill retained; repository metadata added; non-standard top-level `version` moved into the allowed `metadata` map. |
| `punnaraj/verification-before-completion` | 0.1.0 | normalization baseline | Added Agent Skills entrypoint and repository metadata from current Superpowers source. |
| `punnaraj/using-superpowers` | 0.1.0 | normalization baseline | Added Agent Skills entrypoint, platform mapping references, and repository metadata. |
| `punnaraj/writing-plans` | 0.1.0 | normalization baseline | Added Agent Skills entrypoint and repository metadata. |
| `punnaraj/using-git-worktrees` | 0.1.0 | normalization baseline | Added Agent Skills entrypoint and repository metadata. |
| `punnaraj/test-driven-development` | 0.1.0 | normalization baseline | Added Agent Skills entrypoint and repository metadata. |
| `punnaraj/systematic-debugging` | 0.1.0 | normalization baseline | Added Agent Skills entrypoint and repository metadata. |
| `punnaraj/requesting-code-review` | 0.1.0 | normalization baseline | Added Agent Skills entrypoint, reviewer template, and repository metadata. |
| `punnaraj/shared-understanding-gateway` | 0.1.0 | normalization baseline | Source behavior preserved; missing Agent Skills frontmatter was added explicitly. |

### Collection — 1

`punnaraj/skills` remains a collection/corpus and normalization control plane. It was not given a misleading root `SKILL.md`. It now has `repository-metadata.json`, a repository metadata contract, a candidate registry, a prompt-integration registry, an updated catalog, and this report.

### Needs reconciliation — 3

#### `punnaraj/writing-skills`

Observed repository evidence was only a minimal README with no `SKILL.md`. An installed skill with the same name exists, but the repository itself does not yet contain enough provenance to assert that the installed copy is the intended canonical repository content. Status: `needs-review`.

#### `punnaraj/secure-bootstrap-package`

The readable installed skill body references package-contract/cloudflare references, executable scripts, and bootstrap assets, but those support files were not exposed in the available skill resource. Publishing only the entrypoint would create a structurally misleading/broken skill package. Status: `needs-review`.

#### `punnaraj/subagent-driven-development-with-evidence-gates`

The repository name does not exactly match the installed `subagent-driven-development` skill identity. It may be a local derivative rather than a mirror. Status: `needs-review` until historical intent/provenance is reconciled.

### Empty placeholders — 2

- `punnaraj/raos-skills`
- `punnaraj/raos-skills-set`

These were intentionally not populated from their names alone. No behavior was fabricated.

## Prompt integration

`registry/available-skills.xml` now contains the 9 executable normalized skills in the recommended `<available_skills>` shape with `name`, `description`, and canonical GitHub `SKILL.md` location.

Collections, unresolved candidates, and empty placeholders are excluded from the executable registry.

## Central files created/updated in `punnaraj/skills`

- `repository-metadata.json`
- `docs/skill-repository-metadata.md`
- `registry/punnaraj-skill-repositories.json`
- `registry/available-skills.xml`
- `CATALOG.md`
- `docs/superpowers/plans/2026-08-31-agent-skill-repository-normalization.md`
- `docs/reports/2026-08-31-skill-normalization-report.md`

## Verification performed

Fresh GitHub readback was performed on the default branch for all 9 normalized `SKILL.md` entrypoints. Each readback showed YAML frontmatter containing the expected canonical `name` and a non-empty `description`.

Fresh GitHub readback also confirmed:

- repository-level metadata exists and exposes version/version-source for sampled normalized repositories;
- `registry/punnaraj-skill-repositories.json` is present and lists the normalized set;
- `registry/available-skills.xml` is present and includes the 9 executable entries;
- `brainstorming` was re-read after detecting its non-standard top-level `version` field and was corrected by moving version into the standard `metadata` mapping.

## Verification limitation

Formal `skills-ref validate` CLI execution was not performed because this session had GitHub connector access to private repositories but no mounted checkout/authenticated Git environment containing those repositories. For that reason the metadata files intentionally record `validated: false` instead of overstating standards validation.

This means the work is **GitHub-readback structurally verified**, not yet **skills-ref CLI certified**.

## Source fidelity note

The normalized baselines are derived from the currently available installed skill sources and observed repository evidence. Some placeholder repositories had no existing executable body, so the normalized baseline is a controlled repository representation rather than a claim of byte-for-byte historical upstream identity. Provenance is therefore recorded explicitly and versioned as `0.1.0` normalization baseline where no prior repository-controlled version existed.

## Repository write commits

Major normalization commits created during this pass include:

- `punnaraj/brainstorming`: metadata `19fce0a70b03c03165db60e078a53c0908bf6762`; Agent Skills frontmatter correction `87c389aba9f7bfacdba34acc46cee390b3a2c777`
- `punnaraj/verification-before-completion`: entrypoint `333b03127f0b73e17c1ee62a09d040a440526d03`; metadata `38b1b85b500f423ba1d3e0a68e7f4996c57ebf54`
- `punnaraj/using-superpowers`: entrypoint `aa65639cb1ecf4a07bede84ec700472614b51f45`; metadata `8605bc27653c018b8d0f54311e2a1ce9e2d996e4`
- `punnaraj/writing-plans`: entrypoint `80aaf90b75adde2a7fa56bb20a1319f00883396c`; metadata `ac0f7bdd439901d5e2a426c3d53dbb685947a0a2`
- `punnaraj/using-git-worktrees`: entrypoint `20c34819c6aa25c3eae106c2df3696ff918e2902`; metadata `c0076876dfa031d5fd71e68bfe1296c72503a979`
- `punnaraj/test-driven-development`: entrypoint `d282a37869a7169171ab5130802ab2963134cf5a`; metadata `3f925116b1da12d94ffdc3889df1168771f3c826`
- `punnaraj/systematic-debugging`: entrypoint `69cdcfe57a100638c12c35d3ff2f6059b64615d5`; metadata `a89c213cc75a36de9649d22c77717bb8a34b757d`
- `punnaraj/requesting-code-review`: entrypoint `41e284442a7869639ed06098ca4735a0c45fe420`; reviewer template `bbed892fe5477a4edc75a0946add5a0809c3107a`; metadata `c3d244fa85348b0bca37469a36aa8dbb3f84ac2d`
- `punnaraj/shared-understanding-gateway`: entrypoint `7eda51c6c0f02c411ec3a0952327579149537173`; metadata `e4501b56a573382b61fc4af511f6f0a7f88b271d`
- `punnaraj/skills`: plan `c398c925b7c21e36f5d8cef04a203bff64e10ef9`; repository metadata `1fbae6c7f7c63df0cf9ae217a9552816f25f58b8`; metadata contract `9bb885a2179ac6007158bba8fe0ad71635bc8e4b`; registry `707a962f6cfee0a85614c313189d10c21f2e8104`; prompt registry `b87b82adaec417b28faf398abce94e2f1c4515ef`; catalog update `f00e732c8c356eaf82c650358399c52b615eb247`

## Decisions / rulings made during execution

1. **Do not treat repository names as sufficient evidence of executable skill identity.** Cost if wrong: some placeholders may require one additional reconciliation pass instead of being populated immediately.
2. **Do not force collection repositories into a single root skill.** Cost if wrong: a future client may need an adapter/index rather than loading the collection directly.
3. **Use `0.1.0` only as an explicitly labeled normalization baseline where no historical controlled version exists.** Cost if wrong: version numbering may later be remapped, but provenance remains intact.
4. **Do not publish `secure-bootstrap-package` as executable while referenced support material is unavailable.** Cost if wrong: delayed normalization is preferable to a broken package that appears complete.
5. **Do not equate `subagent-driven-development-with-evidence-gates` with upstream `subagent-driven-development` without reconciliation.** Cost if wrong: an extra review step preserves possible local modifications rather than overwriting them.

## Recommended next reconciliation pass

Priority order:

1. Recover provenance/content for `writing-skills` and compare it with the currently installed skill.
2. Recover the missing references/scripts/assets for `secure-bootstrap-package` from its historical source or repository lineage.
3. Compare `subagent-driven-development-with-evidence-gates` against `subagent-driven-development` and classify it as derivative, superseding fork, or distinct skill.
4. Decide whether `raos-skills` and `raos-skills-set` should remain placeholders, become collections, or be retired after historical reconciliation.
5. Run `skills-ref validate` against mounted checkouts and update `agent_skills_compatibility.validated` only after actual CLI success.
