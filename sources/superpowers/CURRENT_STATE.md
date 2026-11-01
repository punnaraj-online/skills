# Current state

Last Updated: 2026-11-01T11:04:01Z

- User authorized durable origin tracking and upstream preservation in this conversation on 2026-11-01.
- OBSERVED: upstream `obra/superpowers` ID `1073224795`, release `v7.0.1`, commit `2ce8aa15d05bd57213e6f746f953aafb7ded7a8b`.
- VERIFIED LOCALLY: heads/tags bundle restored; 209 refs match; 1877 commits; fsck passed.
- SAVED: recovery bundle linked in archive.json; access is limited to the owning ChatGPT account.
- VERIFIED_PUBLISHED: 10 relationship records and 10 matching repository-level UPSTREAM.yaml files. All 25 authored files (15 central including README + 10 per-repository links) were fetched from main and matched byte-for-byte.
- No skill behavior was updated; historical source commits remain UNKNOWN.
- BLOCKED: separate private Git mirror creation (no repository-create connector tool; local gh absent; authorized devices offline).
- OPEN: recover missing A2X protocol/validator; missing entrypoints in writing-skills and custom SDD repositories; review current comparison differences.

Next action: restore the verified bundle to a new private repository when a GitHub CLI environment is online, verify visibility plus all heads/tags, and append its repository ID/location to archive.json. Do not replace the retained bundle until the mirror is verified.

## Publication evidence

Central registry commit: `086c3cacee84b4e7264466a061d8aeb75cef56ea`.

| Repository | Provenance commit |
|---|---|
| punnaraj-online/brainstorming | `783fa9dff8ddae222ed86b3301664f32dc40e862` |
| punnaraj-online/verification-before-completion | `bb4f27c6fc0bc47c9519aabcb852683370079e42` |
| punnaraj-online/using-superpowers | `bfb4948d3d4b08b689e50bba7859d923e7b484df` |
| punnaraj-online/writing-plans | `924b4613f44a2ac7c0d597444410a6e5ec65fb59` |
| punnaraj-online/using-git-worktrees | `096e9965a4448bd7f84a3d8da5331b616639bc94` |
| punnaraj-online/test-driven-development | `8604eca898d6cf3fbce2d32ae7c7d3bfd7723447` |
| punnaraj-online/systematic-debugging | `884023eb7d59f55c7b2a34d4848030f1f7e6c0d1` |
| punnaraj-online/requesting-code-review | `7046fd8bec219b77e40b090d311ce865afd7b3d1` |
| punnaraj-online/writing-skills | `484e8ecb31c5135d244f07dec795c6be426c4d80` |
| punnaraj-online/subagent-driven-development-with-evidence-gates | `276f1659c8630f1716fae99f2bd7cf043d20131a` |

The current-state follow-up is a separate documentation commit. No branches were created or deleted, no visibility was changed, and no executable skill behavior was changed.
