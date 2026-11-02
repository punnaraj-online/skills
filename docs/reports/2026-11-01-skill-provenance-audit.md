# Installed personal skill provenance audit — 2026-11-01

136 personal installed packages; 111 names. Compared 280 plugin-cache SKILL.md plus system skills, central GitHub registry, upstream heads/tags history and selected upstream repositories. Not a forensic scan of offline home computers or every connected cloud storage.

Exact means identical SKILL.md bytes, not whole package, import date, authorship or deployment provenance. Unknown means not established, not permanently lost.

## Findings

| Status | Packages |
|---|---:|
| exact-current-cache | 18 |
| exact-upstream-current | 9 |
| exact-upstream-history | 19 |
| family-known-version-unresolved | 30 |
| provider-family-candidate | 10 |
| owner-attested-original-history-incomplete | 4 |
| punnaraj-context-history-incomplete | 30 |
| source-unresolved | 16 |

136 packages represent 111 names; 25 entries are additional copies of existing names. Do not delete duplicates before comparing support files.

## Priority gaps

- operating-evidence-gates: owner confirms this is a Punnaraj-original, unfinished project intentionally paused because the gates obstructed continuity. references/protocol.md and scripts/validate-decision.mjs remain absent; exact historical baseline is unknown.
- secure-bootstrap-package (both copies): owner confirms this was created with an assistant before the RAOS skill set, possibly as the first skill, and was rarely used. Its exact creation date, original commit and support files remain unknown; package-contract/cloudflare references, package scripts and bootstrap template are absent.
- distill-conversations: owner confirms this is Punnaraj-original, but its source history was not preserved well. The bundle script, artifact contract and bundle template are absent.
- raos-agent and raos-powers: owner confirms that multiple versions and source sets accumulated. Older copies include support resources absent in later copies; consolidation, packaging and continued development are the accepted direction, while the canonical package is still undecided.
- arkcli: owner confirms the family was imported from a cache-visible skill set during an experiment with a Chinese model/service, possibly Shell, and was never used operationally. There are 21 packages / 20 names with missing linked references; the registry indexes 24 names. arkcli-connect, arkcli-doctor, arkcli-infer-endpoint and arkcli-plans are absent. Exact provider, cache version and import date remain unresolved.
- mcp-project-review: bundled workflow-origin.md explicitly says secondary reconstruction; original Computer History event file was not inspected. browser-extension-setup, github-cli-access-check and obsidian-vault-setup also distinguish summaries from original event evidence.
- Superpowers exact historical matches can be restored at file level; unmatched derivatives still need their actual baseline. Newly selected v7.0.1 is a comparison baseline, not the original import version.

## Unresolved source names

- `ai-tools-setup`
- `executive-onedrive-architect`
- `extract-design-system`
- `git-workflow`
- `html-presentation-design`
- `html-presentation-style`
- `knowledge-base-management`
- `mcp-gh-issues`
- `mcp-ui-development`
- `pc-ram-analyzer`
- `sample-agent-tools`
- `sentry-daily`
- `system-connector`
- `workspace-memory`
- `zero-desktop-commander`
- `zero-mcp`

## Owner testimony added 2026-11-02

These statements are preserved as owner testimony, not converted into file-derived facts. They resolve project identity and intent while leaving chronology and exact artifacts explicitly unknown.

- `secure-bootstrap-package`: Punnaraj-original, predates RAOS, old and rarely used; possibly the first skill.
- `operating-evidence-gates`: Punnaraj-original unfinished project; intentionally paused because gates obstructed work continuity.
- `distill-conversations`: Punnaraj-original; weakly preserved source/history.
- `arkcli-*`: imported from a cache skill set during a Chinese-model/service experiment, possibly Shell; never used operationally.
- `raos-*`: multiple versions and source sets; consolidation and packaging accepted as the future direction.

## Inventory

| Skill | Package ID | Status | Missing literal support paths (static candidates) |
|---|---|---|---|
| ai-tools-setup | skill-6ac1508cc0548191a58ae5ccf61f3dc2 | source-unresolved | 3 |
| analyze | skill-6ac1b166268c81919b7a3f73615cb535 | exact-upstream-current | 0 |
| arkcli-agent | skill-6a913c8faf6481919d4baa0ca1912326 | family-known-version-unresolved | 7 |
| arkcli-api-explorer | skill-6a93df34f1fc8191a6c1512147d42010 | family-known-version-unresolved | 2 |
| arkcli-auth | skill-6a93df42020881918aef45a23711696c | family-known-version-unresolved | 7 |
| arkcli-billing | skill-6a93df5014588191846e5089a36eaf7c | family-known-version-unresolved | 1 |
| arkcli-chat | skill-6a93df5d643c8191ba49501b2264f81b | family-known-version-unresolved | 7 |
| arkcli-config | skill-6a93df68bc648191ae7dfc9629ce19ed | family-known-version-unresolved | 3 |
| arkcli-custommodel | skill-6a93df7e782081919de713b00ebec79e | family-known-version-unresolved | 8 |
| arkcli-deploy | skill-6a93df899edc8191ba12e72d8b3b4e87 | family-known-version-unresolved | 2 |
| arkcli-gen | skill-6a93df9e6a688191a0e125120a6df3d7 | family-known-version-unresolved | 4 |
| arkcli-helper | skill-6a93dfa9bb648191a7d44a729e672036 | family-known-version-unresolved | 2 |
| arkcli-iam | skill-6a93dfb4b59081919d7a941401e5ec8e | family-known-version-unresolved | 1 |
| arkcli-models | skill-6a93dfce07608191bb850378d2a36f2e | family-known-version-unresolved | 5 |
| arkcli-onboard | skill-6a93dfdac5548191b2c4c7bd7c18848a | family-known-version-unresolved | 2 |
| arkcli-pricing | skill-6a919311acb481919fb4ef0b60e39f0b | family-known-version-unresolved | 2 |
| arkcli-pricing | skill-6a93dff3e820819190c28e7b6ea8690f | family-known-version-unresolved | 2 |
| arkcli-profile | skill-6a93dfff79dc819195ed0a94a1c4808b | family-known-version-unresolved | 4 |
| arkcli-resources | skill-6a93e00b9be08191b815bbdc836603b5 | family-known-version-unresolved | 0 |
| arkcli-shared | skill-6a93e0189bbc8191ab03879e784ebf2a | family-known-version-unresolved | 7 |
| arkcli-train-finetune | skill-6a93e025614c8191b54ced828eeea697 | family-known-version-unresolved | 5 |
| arkcli-understand | skill-6a93e03305b481919e211fcd0248fc12 | family-known-version-unresolved | 4 |
| arkcli-usage | skill-6a93e04035288191a609414fa69a8c98 | family-known-version-unresolved | 4 |
| auth-and-authorization | skill-6ac1b06345448191bbb5cc10bce9ef7a | exact-current-cache | 0 |
| boring-by-default | skill-6ac1b06345b08191b356f8a0e19b1527 | exact-current-cache | 0 |
| brainstorming | skill-6a93e04c71e0819193e324ad55d6def2 | exact-upstream-history | 0 |
| brainstorming | skill-6aadbe35fc608191850e656ad768952f | family-known-version-unresolved | 0 |
| browser-extension-setup | skill-6ad04b1744dc8191bd2d8add274015a6 | punnaraj-context-history-incomplete | 0 |
| cell-probe | skill-6abbb38a0d5c8191a319004ea35de1d4 | punnaraj-context-history-incomplete | 0 |
| conversation-extract | skill-6adb2db36f8881919f5c5eeb97b4bb11 | punnaraj-context-history-incomplete | 0 |
| conversation-knowledge | skill-6adb5886a9308191a9c7b62600041520 | punnaraj-context-history-incomplete | 0 |
| create-viz | skill-6ac1b166274c819184f7a9a133756a7c | exact-upstream-current | 0 |
| data-context-extractor | skill-6ac1b16627b481919ea374c380084f38 | family-known-version-unresolved | 0 |
| data-modeling-discipline | skill-6ac1b0634614819189ffc13d415a51d9 | exact-current-cache | 0 |
| data-visualization | skill-6ac1b16628088191b2c0ec25e1714c8a | exact-upstream-current | 0 |
| debugging-discipline | skill-6ac1b0634670819196f6a0d47d31d52d | exact-current-cache | 0 |
| dispatching-parallel-agents | skill-6a800be87ec481918f52b3202964f18b | exact-upstream-history | 0 |
| dispatching-parallel-agents | skill-6a93e058638c81918e8d9fe0d384715b | family-known-version-unresolved | 0 |
| distill-conversations | skill-6a93e064d08c81919d3e46c4175d08d2 | owner-attested-original-history-incomplete | 3 |
| error-handling-as-design | skill-6ac1b06346d481918a75c6f5ec970311 | exact-current-cache | 0 |
| executing-plans | skill-6a93e0748c4c819180e8d59c0fe91060 | exact-upstream-history | 0 |
| executive-onedrive-architect | skill-6aaabc3dfb348191a827d160adbe66ff | source-unresolved | 0 |
| explore-data | skill-6ac1b166285c81918fce31ced7cef647 | exact-upstream-current | 0 |
| extract-design-system | skill-6aaabc3e4dbc81919a6db71c2865a749 | source-unresolved | 0 |
| finishing-a-development-branch | skill-6a93e080ecc48191adad44179beb1340 | exact-upstream-history | 0 |
| frontend-design | skill-6aaabc5728688191baf90e5af9c02f3f | exact-upstream-history | 0 |
| git-workflow | skill-6aaabc5721b88191a85cf40080e0acf5 | source-unresolved | 0 |
| github-cli-access-check | skill-6ad1f6d14d188191b62f9f39eb4999f2 | punnaraj-context-history-incomplete | 0 |
| html-presentation-design | skill-6aaabc573aa08191b5fbf8164037b860 | source-unresolved | 0 |
| html-presentation-style | skill-6abba161d3648191a9e5a5405f74df21 | source-unresolved | 0 |
| idempotency-and-side-effects | skill-6ac1b06347308191aedbe479e78d1a98 | exact-current-cache | 0 |
| imagegen | skill-6a800bafdeb08191b97ff1e3b50a22a8 | provider-family-candidate | 1 |
| imagegen | skill-6a93e08f46ec8191bed0d46d3f661151 | exact-current-cache | 7 |
| knowledge-base-management | skill-6aaaa087f39c81919588d3c0d79ad270 | source-unresolved | 0 |
| mcp-builder | skill-6aaabc6f0b948191a99464445939a220 | exact-upstream-history | 0 |
| mcp-gh-issues | skill-6aaabc884fcc8191974b5b065a1e595d | source-unresolved | 0 |
| mcp-project-review | skill-6ad3dce079948191a5af7b989d2353eb | punnaraj-context-history-incomplete | 0 |
| mcp-ui-development | skill-6aaabc8872848191bef13aefb1d568a8 | source-unresolved | 0 |
| memory-management | skill-6a94342593508191a3571d45bc3de760 | family-known-version-unresolved | 0 |
| migrate-workflows | skill-6a9c00d3584c8191b8efe4e496dc996a | provider-family-candidate | 0 |
| migration-safety | skill-6ac1b063478c8191a3f5f7da0e46991a | exact-current-cache | 0 |
| mobile-ios-design | skill-6aaabc8821488191a40537968a559ee0 | exact-upstream-current | 0 |
| nirv-terminal-path | skill-6ad04dc3eb7081919b4795efb56f9a4d | exact-current-cache | 0 |
| observability-by-default | skill-6ac1b06347e481918fc714e2fdc5a359 | exact-current-cache | 0 |
| obsidian-vault-setup | skill-6ad4ae5e636c8191b26847a638ad5400 | punnaraj-context-history-incomplete | 0 |
| openai-docs | skill-6a800bbab640819185de5d83811934f7 | provider-family-candidate | 0 |
| operating-evidence-gates | skill-6a93e09a472881918425dc4539d962bc | owner-attested-original-history-incomplete | 2 |
| pc-ram-analyzer | skill-6aaabc890df88191bd6a3413dc01fae1 | source-unresolved | 0 |
| performance-and-scaling | skill-6ac1b0634840819192925b0ad12aa7f3 | exact-current-cache | 0 |
| plugin-creator | skill-6a800bc3d59c81919cd4f04e4caeed77 | provider-family-candidate | 1 |
| plugin-creator | skill-6a91ba39db20819199e7a2468d840192 | provider-family-candidate | 7 |
| plugin-creator | skill-6a93e0a4f8c08191a9696a722f6bc8fb | provider-family-candidate | 7 |
| query-discipline | skill-6ac1b063489481919ce95d229112c68b | exact-current-cache | 0 |
| raos-agent | skill-6a86e5e25a90819184c9247a3ff37c51 | punnaraj-context-history-incomplete | 0 |
| raos-agent | skill-6a93de72bbb48191834ac57488e895e5 | punnaraj-context-history-incomplete | 2 |
| raos-assumption-audit | skill-6a800c581fb481918eded29f38f6bc7a | punnaraj-context-history-incomplete | 0 |
| raos-assumption-audit | skill-6a93de7cdd1481918f689b14eb2d0d6d | punnaraj-context-history-incomplete | 0 |
| raos-bias-expose | skill-6a800c5764e08191bba52e67e197523a | punnaraj-context-history-incomplete | 0 |
| raos-bias-expose | skill-6a93de8804248191883130cc47a16f9d | punnaraj-context-history-incomplete | 0 |
| raos-compliance-score | skill-6a800c5831f4819192f95ee8323f6f3c | punnaraj-context-history-incomplete | 0 |
| raos-compliance-score | skill-6a93de9361f48191a6f8b1502bc9eb10 | punnaraj-context-history-incomplete | 0 |
| raos-constraint-check | skill-6a800c579c508191a38468acc388cdbb | punnaraj-context-history-incomplete | 0 |
| raos-constraint-check | skill-6a93de9d88288191a4c074ee709c5086 | punnaraj-context-history-incomplete | 0 |
| raos-epistemic-audit | skill-6a800c585ba881919d65ff73032c88b8 | punnaraj-context-history-incomplete | 0 |
| raos-epistemic-audit | skill-6a93deb613708191b4de6d53c6b0889c | punnaraj-context-history-incomplete | 0 |
| raos-ethics-review | skill-6a800c57f24c8191aaf88038d2887d05 | punnaraj-context-history-incomplete | 0 |
| raos-ethics-review | skill-6a93dee777bc81918fbfc561cf35b834 | punnaraj-context-history-incomplete | 0 |
| raos-feedback-loop | skill-6a800c58f9bc8191b1e3a3828128093f | punnaraj-context-history-incomplete | 0 |
| raos-feedback-loop | skill-6a93dedc0f2881919dd63bee2ee71139 | punnaraj-context-history-incomplete | 0 |
| raos-longevity-check | skill-6a93ded26b108191acd2a574466ddfac | punnaraj-context-history-incomplete | 0 |
| raos-powers | skill-6a800bfa47588191874a9ea0e467dc36 | punnaraj-context-history-incomplete | 0 |
| raos-powers | skill-6a93e0ca851c8191905f3405534b46f7 | punnaraj-context-history-incomplete | 4 |
| raos-resilience-design | skill-6a800c5814808191960aadab5dd9f89a | punnaraj-context-history-incomplete | 1 |
| raos-resilience-design | skill-6a93dec821a081918ca3df14b343a14c | punnaraj-context-history-incomplete | 0 |
| receiving-code-review | skill-6a800be87fa08191a813381274a498b4 | exact-upstream-history | 0 |
| receiving-code-review | skill-6a91ba53a3548191a471f224576cabd8 | exact-upstream-history | 0 |
| receiving-code-review | skill-6a93e0da13348191a85e46bbb2c1a0a6 | exact-upstream-history | 0 |
| requesting-code-review | skill-6a800be87fcc81918663a000eda6eb76 | exact-upstream-history | 0 |
| review-agent | skill-6a91ba88107c8191a09cc93119b4d488 | exact-current-cache | 0 |
| review-agent | skill-6a93e0ed7aa4819194363ba66e9ddb8a | exact-current-cache | 0 |
| sample-agent-tools | skill-6aaabca4cfb88191a12afc4d8c6a71c7 | source-unresolved | 0 |
| secure-bootstrap-package | skill-6a91ba9b7bdc81918c510886f62bba71 | owner-attested-original-history-incomplete | 6 |
| secure-bootstrap-package | skill-6a93e0fa39d081919c8edf467635b6ce | owner-attested-original-history-incomplete | 6 |
| security-discipline | skill-6ac1b06348e88191aa3c305318751770 | exact-current-cache | 0 |
| sentry-daily | skill-6aaabca3110c8191b3b5f1d1caf8ea0b | source-unresolved | 0 |
| shared-understanding-gateway | skill-6acff25c23148191b35b961bb5f93245 | punnaraj-context-history-incomplete | 2 |
| sites-building | skill-6a9c00ff35a08191afb1256f35e5f104 | provider-family-candidate | 3 |
| sites-hosting | skill-6a9c010acd648191930eecd74951db91 | provider-family-candidate | 1 |
| skill-installer | skill-6a93e113453c8191b4d7e6dc0a7ff545 | exact-current-cache | 2 |
| sql-queries | skill-6ac1b16628b88191aac6661580474d9f | exact-upstream-current | 0 |
| statistical-analysis | skill-6ac1b16629188191a4762d29dbfb96ed | exact-upstream-current | 0 |
| subagent-driven-development | skill-6a93e1236b5c81919f96fdeb72d669f4 | exact-upstream-history | 0 |
| subagent-driven-development-with-evidence-gates | skill-6aab6165c5d8819191ce2127d09d0e53 | punnaraj-context-history-incomplete | 1 |
| system-connector | skill-6aa1421d40588191beae460c7edddb38 | source-unresolved | 7 |
| systematic-debugging | skill-6a91bb39de288191909c242f78b8f461 | exact-upstream-history | 0 |
| systematic-debugging | skill-6ac1fbd6cd588191a4b0e9b7e093e4bf | family-known-version-unresolved | 0 |
| task-management | skill-6a9434838d4c8191bd1e741d2eed3331 | family-known-version-unresolved | 0 |
| template-creator | skill-6a993c59e934819180f62c3deac8775e | provider-family-candidate | 5 |
| test-driven-development | skill-6a800be880808191b2728ad9c80ccb51 | exact-upstream-history | 0 |
| test-driven-development | skill-6a91bb6919ec81918ab4cd7ba8e0c078 | exact-upstream-history | 0 |
| testing-with-discernment | skill-6ac1b063494c8191b734c15a863532ad | exact-current-cache | 0 |
| think-before-coding | skill-6ac1b06349a48191a63d431d83bbbffc | exact-current-cache | 0 |
| using-git-worktrees | skill-6a91bb7bdb908191904909e58564e8c9 | exact-upstream-history | 0 |
| using-git-worktrees | skill-6a93e14a31c88191b13093a265eacbd6 | exact-upstream-history | 0 |
| using-superpowers | skill-6a800be880e481918511386fa331379b | exact-upstream-history | 0 |
| using-superpowers | skill-6a93e16434c48191a07d12d2e7768120 | exact-upstream-history | 3 |
| validate-data | skill-6ac1b166298081918e1e44afcd569035 | exact-upstream-current | 0 |
| verification-before-completion | skill-6a91bba9e9588191b6f38071e6f65d85 | exact-upstream-history | 0 |
| verification-before-completion | skill-6a941afc77608191a5896e8bdd97a714 | family-known-version-unresolved | 0 |
| visualize | skill-6aa1414d77ac8191bc3de11158834f6b | provider-family-candidate | 1 |
| workspace-memory | skill-6aa5adfe628081918e579d134f7ef7aa | source-unresolved | 0 |
| write-query | skill-6ac1b16629ec8191b15ed63ef31ecc51 | exact-upstream-current | 0 |
| writing-plans | skill-6a93e17b292881919197eabe783ff12d | family-known-version-unresolved | 0 |
| writing-skills | skill-6aaabca4769c8191b0c0b38d36387d12 | family-known-version-unresolved | 1 |
| zero-desktop-commander | skill-6abb3a15b0288191a878a5334fdfca69 | source-unresolved | 0 |
| zero-mcp | skill-6ad3d5df32e08191af3c44adf4edd3b3 | source-unresolved | 0 |

## Method and recovery

The companion JSON contains entrypoint SHA-256 / Git blob hashes, exact upstream commit/path witnesses, cache paths, inspected source trees and absent-reference candidates. Relative sibling links can fail because imported folders use opaque IDs even when the named skill exists. No runtime tests or skill edits were performed.

Preserve original snapshots, licenses, full support trees, upstream repository IDs and pinned commits. Record derived_from separately from the current comparison version. Keep unknown historical fields null; never backfill latest as original. Reconcile duplicate packages by ID. Recover offline cache/Computer History and Dropbox corpus only when reachable.

External discovery: https://antigravity.google/docs/migration/workflows-to-skills ; https://github.com/anthropics/knowledge-work-plugins ; https://github.com/anthropics/skills ; https://github.com/wshobson/agents .
