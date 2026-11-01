# Skills Corpus

Central repository for collecting, indexing, comparing, and distilling reusable agent skills from multiple sources.

The repository treats vendor skill packs as **source material**, not as the final architecture. Original provenance is preserved; reusable patterns are classified separately so equivalent ideas from BytePlus, Superpowers, RAOS, OpenAI, and other sources can be compared without losing their origin.

## Start here

1. [CATALOG.md](CATALOG.md) — human-readable table of contents and functional grouping.
2. [docs/pattern-map.md](docs/pattern-map.md) — the emerging cross-vendor shape of the skill system.
3. [sources/byteplus/README.md](sources/byteplus/README.md) — first indexed source corpus: BytePlus `arkcli-*` skills.
4. [registry/byteplus-arkcli.json](registry/byteplus-arkcli.json) — machine-readable source registry and integrity hashes.

5. [Superpowers provenance and recovery](sources/superpowers/README.md) — pinned upstream, restorable Git history, and per-skill relationship records.

## Repository model

```text
skills/
├── README.md
├── CATALOG.md
├── docs/
│   └── pattern-map.md
├── registry/
│   └── byteplus-arkcli.json
└── sources/
    └── byteplus/
        └── README.md
```

This is intentionally a **reference-first** layout. Source packages stay identifiable by vendor/origin. The classification layer describes what each skill *does* rather than forcing vendor naming into the final RAOS model.

## Functional layers

```text
FOUNDATION   identity · auth · profile · config · shared contracts
OBSERVE      doctor · inventory · usage · pricing · telemetry
DECIDE       classify · route · policy · validate · compare
ACT          create · update · deploy · connect · upload · delete
VERIFY       readback · integrity · version · provenance · rollback
ORCHESTRATE  agent · session · workflow · MCP · composite skills
GOVERN       IAM · billing · quota · confirmation · destructive boundary
DISCOVERY    API exploration · understand · helper · onboarding
```

## Source policy

- Preserve provenance before refactoring.
- Do not silently merge skills from different sources.
- Reuse by reference where possible; copy only when an independent maintained implementation is intentionally created.
- Record immutable hashes when available.
- Separate deterministic procedures from model-dependent reasoning.
- Treat destructive actions, authentication, billing, and permission changes as explicit control boundaries.

## Current corpus

The first indexed corpus is BytePlus `arkcli-bp`: 24 managed skills with a source manifest containing integrity hashes. The corpus includes agent lifecycle, authentication, diagnostics, models, deployment, usage, pricing, IAM, billing, MCP/vault integration, fine-tuning, and supporting workflows.

This repository is expected to grow into a comparative corpus and, later, a refinery for extracting atomic skills, reusable routines, composite skills, policies, and execution contracts.
