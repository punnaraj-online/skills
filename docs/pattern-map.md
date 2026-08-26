# Skill Pattern Map

This document describes the **shape** emerging across skill packs. It is deliberately vendor-neutral.

## Core execution loop

```text
CAPTURE INTENT
    ↓
RESOLVE IDENTITY / CONTEXT
    ↓
OBSERVE CURRENT STATE
    ↓
CLASSIFY / ROUTE
    ↓
CHECK POLICY / COST / PERMISSION
    ↓
EXECUTE
    ↓
READ BACK / VERIFY
    ↓
RECORD EVIDENCE
    ↓
RESUME / RETRY / ESCALATE
```

The important observation is that many apparently different skills are variations of this same graph.

## Layer model

### 1. Foundation

Provides stable context used by every later action.

```text
identity
profile
credentials
environment
shared execution contract
```

### 2. Observation

Answers "what is true now?" before deciding what to do.

```text
doctor
inventory
usage
pricing
resource state
telemetry
```

### 3. Decision

Turns observations and user intent into an executable route.

```text
intent classification
resource routing
validation
policy checks
cost checks
permission checks
```

### 4. Action

Performs one bounded state transition.

```text
create
update
connect
deploy
upload
start / stop
delete
```

### 5. Verification

Determines whether the intended state actually exists.

```text
readback
integrity check
version check
provenance check
postcondition verification
```

### 6. Orchestration

Composes atomic actions into longer-lived behavior.

```text
agent
session
workflow
MCP integration
long-running operations
composite skills
```

### 7. Governance

Controls blast radius and responsibility.

```text
IAM
billing
quota
confirmation gates
destructive boundaries
credential boundaries
```

## Three kinds of reusable material

A source skill can contribute at three different levels:

```text
SOURCE SKILL
   ├── procedure      → deterministic commands / state transitions
   ├── policy         → when an action is allowed, blocked, retried, confirmed
   └── reasoning      → semantic classification, selection, comparison, escalation
```

This distinction matters because not every extracted behavior needs an AI model. Deterministic procedures and policies should stay deterministic whenever possible; model reasoning is reserved for ambiguity and semantic judgment.

## Repetition → abstraction

A pattern should not become a new generic skill just because it appears once.

```text
one occurrence      → source-specific behavior
repeated occurrence → candidate pattern
stable repetition   → atomic skill / contract
coordinated atoms   → routine
reused routine      → composite skill
stable composition  → workflow/runtime graph
```

Complexity is therefore earned by observed repetition rather than invented in advance.

## Example: BytePlus `arkcli-agent`

The vendor-specific skill contains several generic mechanisms:

```text
agent management
├── authentication gate
├── model resolver
├── skill resolver
├── environment resolver
├── mutation confirmation
├── structured ID capture
├── post-write readback
├── pagination
├── long-running event continuation
├── bounded retry
└── MCP credential/OAuth handling
```

A later refinery pass can compare these mechanisms against Superpowers and RAOS implementations and decide whether they are the same primitive, related variants, or genuinely different contracts.

## Provenance rule

```text
Source repositories/files are canonical.
Classification is metadata.
Distilled skills are new implementations.
```

A distilled implementation must retain references to the source material that motivated it. This keeps the corpus reconstructable without copying every dependency into every composite skill.
