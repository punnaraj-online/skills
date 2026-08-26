# BytePlus arkcli Skill Source

Source corpus discovered under Dropbox `/skills`.

Owner/product manifest identifies the set as:

```text
owner:   arkcli
product: arkcli-bp
skills:  24
```

This directory currently records the source inventory and provenance. The original source files remain canonical until they are copied here byte-for-byte in a later source-ingestion pass.

## Inventory

```text
arkcli-agent
arkcli-api-explorer
arkcli-auth
arkcli-billing
arkcli-chat
arkcli-config
arkcli-connect
arkcli-custommodel
arkcli-deploy
arkcli-doctor
arkcli-gen
arkcli-helper
arkcli-iam
arkcli-infer-endpoint
arkcli-models
arkcli-onboard
arkcli-plans
arkcli-pricing
arkcli-profile
arkcli-resources
arkcli-shared
arkcli-train-finetune
arkcli-understand
arkcli-usage
```

## High-value reference patterns

### `arkcli-shared`
Common execution contract inherited by leaf skills.

### `arkcli-doctor`
Diagnostic router with resource-first diagnosis, structured evidence, and explicit retry boundaries.

### `arkcli-agent`
Agent/session lifecycle orchestration with skill selection, MCP/vault/OAuth handling, pagination, confirmation, post-write readback, and long-running event continuation.

### `arkcli-auth` / `arkcli-profile` / `arkcli-config`
Separation of identity, authentication, profile context, and configuration.

### `arkcli-usage` / `arkcli-pricing` / `arkcli-billing`
A useful split between consumption observation, price discovery, and account billing state.

## Provenance

The corresponding integrity values are stored in [`../../registry/byteplus-arkcli.json`](../../registry/byteplus-arkcli.json).

The source pack is valuable primarily as architectural reference material. BytePlus-specific commands should not be generalized by simple renaming; generic RAOS skills should be created only after cross-source comparison and explicit distillation.
