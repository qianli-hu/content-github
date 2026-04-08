# State Model

## Core Position

State is not "the exact final output."
State is the semantic package required to reproduce the story point reliably.

The system should optimize for:

- stable meaning
- stable canon
- stable character identity
- stable scene feel

The system does not need:

- exact byte-for-byte text reproduction
- exact pixel-for-pixel image reproduction

## Stability Layers

### 1. Semantic Stability

This should be preserved strongly.

Includes:

- canon facts
- who knows what
- relationship deltas
- unresolved threads
- scene purpose
- emotional arc
- creator config and story locks

### 2. Render Stability

This may drift within limits.

Includes:

- exact wording polish
- exact panel composition
- exact crop choice
- exact lighting nuance
- exact facial expression details

### 3. Provenance Stability

This must remain auditable.

Includes:

- parent commit lineage
- config hash
- grounding refs used
- model/version used
- judge outputs
- publish and trim decisions

## Canonical Unit: Semantic Commit

Every branch history unit should be a semantic commit.

A semantic commit contains:

- commit metadata
- scene manifest
- semantic diff against parent
- preferred render reference
- review summary

## Scene Manifest

The scene manifest is the canonical scene package.

It should contain:

### Narrative Layer

- scene purpose
- full scene text
- narration policy
- dialogue policy

### Canon Layer

- hard facts
- locked facts
- who is present
- location
- time
- object state

### Character Layer

- character knowledge state
- relationship state
- emotional state
- voice constraints

### Feeling Layer

- tone tags
- emotion vector
- pacing
- stakes
- intimacy
- suspense

### Shot Layer

Shot specs should be explicit.

At minimum:

- establishing shot
- close-up
- reaction shot
- object insert
- over-the-shoulder
- two-shot
- transition panel

Not every scene needs all shot types, but the shot grammar should be explicit.

### Grounding Layer

References for:

- characters
- outfits
- locations
- props
- visual style

### Render Policy Layer

Rules like:

- allowed visual drift
- preferred panel count
- style strictness
- whether rerender is allowed without human approval

## Grounding Packs

Grounding packs should be first-class reusable assets.

Suggested pack types:

- `character_pack`
- `location_pack`
- `prop_pack`
- `style_pack`

Each pack should contain:

- descriptive text
- canonical refs
- hash ids
- constraints

## Render Variants

A render variant is a realization of a semantic commit.

It should contain:

- panel image refs
- final captions
- render model and version
- exact asset hashes
- variant score

Render variants are replaceable.
Semantic commits are the stronger identity layer.

## Reproducibility Standard

For MVP, a rerun is acceptable if it preserves:

- same scene purpose
- same canon facts
- same character identity
- same emotional shape
- same style family

This is semantic reproducibility, not exact output reproducibility.

## Storage Rules

- store full text in full
- store full semantic manifests
- store semantic diffs
- store grounding refs separately from render outputs
- keep render variants separate from canonical semantics
- keep review outputs attached to the commit or branch decision

## Drift Policy

Allowed drift:

- wording polish
- panel framing variation
- facial nuance
- lighting nuance

Forbidden drift unless explicitly authored:

- canon contradiction
- character personality break
- wrong knowledge state
- wrong relationship state
- wrong scene purpose

## State Consistency Checks

The review layer should verify:

- no hard canon violations
- no knowledge leaks
- no unacceptable character drift
- no scene-purpose drift
- no unacceptable grounding drift
