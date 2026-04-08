# Quality Harness

## Goal

Quality is the product.

The platform assumes first-pass generation is unsafe by default.
Accepted content is produced through a harness, not a single model call.

## Core Bet

AI can review and judge story quality reliably enough to be useful for:

- publish gating
- branch trimming
- PR recommendation
- rerender validation

Not perfectly.
Reliably enough to filter, explain, and escalate.

## Default Loop

The product requirement is a quality harness with:

- preflight validation
- generation
- judging
- repair
- logging
- publish, hide, or escalate

`RALPH` is allowed as an implementation pattern, but it is not the product requirement.

## Pipeline

### 1. Request Intake

Input:

- parent semantic commit
- rewrite intent
- story locks
- creator config
- grounding packs

### 2. Preflight

Check:

- is the request understandable
- does it conflict with locked canon
- is the request low-risk or high-risk
- can existing grounding packs support it
- does it likely require a PR rather than another visible branch

### 3. Produce

Generator creates:

- child scene manifest
- child text
- shot specs
- diff summary
- optional render instructions

### 4. Judge

Judge models score:

- canon consistency
- character identity
- scene-purpose consistency
- feeling fidelity
- grounding fidelity
- rewrite-intent satisfaction
- readability
- novelty
- branch clutter risk
- PR merge fitness

Judges should emit:

- hard fails
- ambiguity flags
- repair hints
- trim recommendation
- PR recommendation

### 5. Repair

If a score fails:

- identify failure type
- produce targeted repair instruction
- retry a bounded number of times

### 6. Decide

Possible outcomes:

- publish and show
- publish but hide by default
- reject
- escalate to operator review
- suggest PR instead of visible branch

### 7. Learn

For MVP, learning means operational improvement:

- log failure categories
- log judge-human disagreement
- refine prompts
- refine thresholds
- refine trim policy

Later this can become:

- preference modeling
- judge tuning
- RLHF or DPO-style optimization

## Review Rubric

Suggested axes, each scored 1-5:

- `canon_consistency`
- `character_identity`
- `scene_purpose_match`
- `scene_feel_match`
- `grounding_match`
- `fork_intent_match`
- `clarity`
- `novelty`

## Suggested Decisions

Publish-visible:

- no critical fail
- strong semantic consistency
- acceptable novelty
- low clutter risk

Publish-hidden:

- semantically valid
- but redundant or low novelty

Reject:

- canon break
- knowledge leak
- major character break
- scene-purpose drift

## Why Human Review Still Exists

Week one should keep operator review for:

- top branches
- failed repairs
- merge conflicts
- threshold calibration
- judge disagreement cases

Human review is how we bootstrap trust in the judge layer.

## Persisted Outputs

For every decision, store:

- input bundle hash
- config hash
- grounding refs used
- model ids
- raw scores
- repair attempts
- final decision
- visibility decision
- PR recommendation
- operator override if any
