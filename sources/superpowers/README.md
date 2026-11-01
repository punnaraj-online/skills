# Superpowers provenance and recovery

Status: Active — Last Updated: 2026-11-01T11:04:01Z

Source: [obra/superpowers](https://github.com/obra/superpowers) — GitHub repository ID `1073224795`.
Comparison baseline: `v7.0.1` / `2ce8aa15d05bd57213e6f746f953aafb7ded7a8b`. This is a new reference point, not an invented origin for earlier Punnaraj skills.

## Preserved source

[Git history bundle](https://chatgpt.com/library?file_id=libfile_335e8c1ce43c8191801af61ba1ae5aa6&account_id=6e695ab4-ac22-49dc-ba10-68d8f8ad59bc) contains 209 branch/tag refs and 1877 reachable commits, 8232593 bytes.
SHA-256: `2e5f1018cebaec62687b514e6221795f91b7d68bc060815be3ff02f88166e98c`.
See [archive.json](archive.json) for the exact ref inventory and exclusions. The bundle was restored into a fresh bare repo, every captured branch/tag ref matched, and git fsck passed. Git HEAD is not carried by bundle refs: set it explicitly after restoring.

```sh
sha256sum superpowers-v7.0.1-heads-tags.bundle
git clone --bare superpowers-v7.0.1-heads-tags.bundle superpowers.git
git -C superpowers.git symbolic-ref HEAD refs/heads/main
git -C superpowers.git fsck --full
git clone superpowers.git superpowers-working
git -C superpowers-working checkout --detach 2ce8aa15d05bd57213e6f746f953aafb7ded7a8b
```

The retained bundle currently requires this ChatGPT account's file access. GitHub collaborators do not automatically gain access through the registry link. A separate private Git mirror remains pending: the connector cannot create repositories and authorized CLI devices were offline. Do not describe this as an already-published mirror.

## Skill links

- [punnaraj-online/brainstorming](https://github.com/punnaraj-online/brainstorming/blob/main/UPSTREAM.yaml) — [pinned inspection](https://github.com/punnaraj-online/brainstorming/tree/65ca0eaf9b5e7fdbd12835e6db157f5619a6437f) — [registry](../../registry/superpowers/brainstorming.json): REVIEW_REQUIRED
- [punnaraj-online/verification-before-completion](https://github.com/punnaraj-online/verification-before-completion/blob/main/UPSTREAM.yaml) — [pinned inspection](https://github.com/punnaraj-online/verification-before-completion/tree/38b1b85b500f423ba1d3e0a68e7f4996c57ebf54) — [registry](../../registry/superpowers/verification-before-completion.json): IDENTICAL_SUBTREE
- [punnaraj-online/using-superpowers](https://github.com/punnaraj-online/using-superpowers/blob/main/UPSTREAM.yaml) — [pinned inspection](https://github.com/punnaraj-online/using-superpowers/tree/8605bc27653c018b8d0f54311e2a1ce9e2d996e4) — [registry](../../registry/superpowers/using-superpowers.json): REVIEW_REQUIRED
- [punnaraj-online/writing-plans](https://github.com/punnaraj-online/writing-plans/blob/main/UPSTREAM.yaml) — [pinned inspection](https://github.com/punnaraj-online/writing-plans/tree/ac0f7bdd439901d5e2a426c3d53dbb685947a0a2) — [registry](../../registry/superpowers/writing-plans.json): REVIEW_REQUIRED
- [punnaraj-online/using-git-worktrees](https://github.com/punnaraj-online/using-git-worktrees/blob/main/UPSTREAM.yaml) — [pinned inspection](https://github.com/punnaraj-online/using-git-worktrees/tree/c0076876dfa031d5fd71e68bfe1296c72503a979) — [registry](../../registry/superpowers/using-git-worktrees.json): REVIEW_REQUIRED
- [punnaraj-online/test-driven-development](https://github.com/punnaraj-online/test-driven-development/blob/main/UPSTREAM.yaml) — [pinned inspection](https://github.com/punnaraj-online/test-driven-development/tree/3f925116b1da12d94ffdc3889df1168771f3c826) — [registry](../../registry/superpowers/test-driven-development.json): REVIEW_REQUIRED
- [punnaraj-online/systematic-debugging](https://github.com/punnaraj-online/systematic-debugging/blob/main/UPSTREAM.yaml) — [pinned inspection](https://github.com/punnaraj-online/systematic-debugging/tree/a89c213cc75a36de9649d22c77717bb8a34b757d) — [registry](../../registry/superpowers/systematic-debugging.json): REVIEW_REQUIRED
- [punnaraj-online/requesting-code-review](https://github.com/punnaraj-online/requesting-code-review/blob/main/UPSTREAM.yaml) — [pinned inspection](https://github.com/punnaraj-online/requesting-code-review/tree/c3d244fa85348b0bca37469a36aa8dbb3f84ac2d) — [registry](../../registry/superpowers/requesting-code-review.json): REVIEW_REQUIRED
- [punnaraj-online/writing-skills](https://github.com/punnaraj-online/writing-skills/blob/main/UPSTREAM.yaml) — [pinned inspection](https://github.com/punnaraj-online/writing-skills/tree/6e4056c8ea12e557ae0cd25555ee24e7be05d2ee) — [registry](../../registry/superpowers/writing-skills.json): MISSING_ENTRYPOINT
- [punnaraj-online/subagent-driven-development-with-evidence-gates](https://github.com/punnaraj-online/subagent-driven-development-with-evidence-gates/blob/main/UPSTREAM.yaml) — [pinned inspection](https://github.com/punnaraj-online/subagent-driven-development-with-evidence-gates/tree/b79ffce5d9ff2cd150dd6f0e5b5dda4bfee4b34d) — [registry](../../registry/superpowers/subagent-driven-development-with-evidence-gates.json): MISSING_ENTRYPOINT

## Maintenance contract

1. Resolve repository IDs when names/owners change. Keep old locations in history; never infer deletion from one 404.
2. Record upstream repository ID, skill path, full commit, tag, local inspected commit, license and evidence. Historical derivation remains UNKNOWN until proven.
3. Keep comparison reference separate from adopted base. New releases do not silently change either local behavior or historical lineage.
4. Before modifying a skill, compare the original adopted base (if known), maintained copy, and proposed release. If the base is unknown, record the limitation rather than claiming a three-way merge.
5. Record ACCEPT / ADAPT / DEFER with reason, tests and resulting local commit. Update adopted-base fields only when the adoption actually happens. Preserve Punnaraj-specific decisions and evidence gates separately.
6. Keep immutable snapshots for each adoption; never overwrite the only recovery copy. Confirm restore, reference-file completeness, license and executable modes.
7. Append dated state/decision records after material actions. This is a workflow requirement, not a scheduled automation.
8. Registry records and per-repository UPSTREAM.yaml carry the same relationship. They are repository metadata, not runtime instructions or proof of installation in every account.

Upstream attribution: Jesse Vincent; [preserved MIT license](LICENSE.upstream). The Punnaraj A2X implementation is not in this upstream archive and remains a separate recovery task.
