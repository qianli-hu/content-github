# Architecture

## Principle

Build a narrow system with a strong core model:

- one app
- one database
- one blob store
- one quality harness
- semantic commits as the source of truth
- render variants as replaceable outputs

## Recommended Stack

- frontend: Next.js
- app hosting: Vercel
- code hosting: GitHub
- database: Postgres
- blob storage: Cloudflare R2 or S3
- queue: Redis or Postgres-backed jobs
- models:
  - one main generation model
  - one or more cheaper judge models
  - optional image model for manga panels later

## High-Level System

```text
Reader / Creator UI
  |
  +-- Graph View
  +-- Canvas View
  +-- Diff View
  +-- Pull Request View
  +-- Creator Config View
  +-- Review Comment View
  |
API Layer
  |
  +-- Repo Service
  +-- Story Service
  +-- Commit Service
  +-- Fork Service
  +-- Pull Request Service
  +-- Review Service
  +-- Tree Service
  +-- Comment Service
  |
Postgres
  |
  +-- story_repos
  +-- stories
  +-- branches
  +-- semantic_commits
  +-- scene_manifests
  +-- pull_requests
  +-- reviews
  +-- presets
  |
Blob Store
  |
  +-- grounding_packs
  +-- render_variants
  +-- canonical_refs
  +-- temporary_previews
  |
AI Harness
  |
  +-- preflight
  +-- produce
  +-- judge
  +-- repair
  +-- publish
  +-- trim
```

## Core Entities

### Story Repo

Creator-facing workspace.

Contains:

- creator id
- active stories
- available presets
- branch policy
- trim policy
- PR policy

### Story

Logical work inside a repo.

Contains:

- story bible
- style bible
- generation config
- grounding pack refs
- branches

### Branch

A named line of story evolution.

Contains:

- branch id
- parent branch id
- head commit id
- visibility state
- branch policy

### Semantic Commit

The canonical history unit.

Contains:

- commit id
- parent commit id
- story id
- branch id
- scene manifest
- diff summary
- config hash
- review summary

### Scene Manifest

The semantic package for a scene.

Contains:

- scene purpose
- full text
- canon facts
- character knowledge and relationship state
- feeling fingerprint
- shot specs
- grounding refs
- render policy

### Render Variant

A specific realization of a semantic commit.

Contains:

- variant id
- commit id
- panel images
- captions
- model/version
- exact asset hashes
- judge summary

### Pull Request

Proposal to merge one branch into another.

Contains:

- source branch or source commit
- target branch
- semantic diff summary
- AI recommendation
- final decision

### Review Comment

A structured piece of feedback attached to a commit, scene, or branch.

It can contain:

- plain text critique
- tagged issue type
- suggested rewrite direction
- optional branch spawn instruction

## Key Architectural Rule

The database stores semantics and history.
The blob store stores large assets.

Do not use GitHub as the runtime story storage layer.

## UX Surface Model

The product should expose two primary surfaces, plus supporting ones.

### 1. Graph View

Purpose:

- inspect branch history
- hover scene previews
- compare branches
- open PRs
- understand trim state

This should feel like a polished Git graph tool, but scene-first.

### 2. Canvas View

Purpose:

- visualize the story in full
- trace a branch through scene blocks
- inspect 2x2 storyboard cards
- revise a selected scene
- respond to comments
- preview AI rewrites
- commit or open PR

This should feel like a premium narrative canvas, not a code file editor or prose editor.

### 3. Diff View

Purpose:

- compare semantic deltas
- compare prose changes
- compare scene feel and shot changes

### 4. Pull Request View

Purpose:

- review merge rationale
- inspect AI recommendation
- accept or reject

## UX Rules

Borrow from VS Code:

- strong mode separation
- tabbed work contexts
- side utility panels
- source-control flow

Simplify versus VS Code:

- no file tree as the primary interaction
- no dense icon jungle
- no raw Git jargon in the main reading path
- no tiny developer controls in the core canvas surface

The center of the product should always feel like a story workspace.

## Data Flows

### Story Setup

1. creator opens repo
2. chooses preset
3. sets reader profile and genre blend
4. previews sample output
5. saves story config

### Open Canvas View

1. user opens a branch from Graph View
2. system loads the current semantic commit
3. center pane shows a visual sequence of scene blocks with 2x2 storyboard previews
4. selected block opens details and actions in the side inspector
5. user previews, revises, commits, or opens a PR

### Branch From Here

1. load parent semantic commit
2. load story locks and grounding packs
3. create candidate child manifest
4. run AI judges
5. repair or reject if needed
6. create child branch head commit

### Publish Branch

1. persist semantic commit
2. persist preferred render variant if needed
3. store review evidence
4. score visibility and duplication risk
5. show or hide in default tree

### Open Pull Request

1. choose source branch
2. choose target branch
3. generate semantic diff
4. run quality and merge judges
5. recommend accept, reject, or manual review
6. if accepted, create merged head commit

### Feedback To Branch

1. reviewer comments on a commit or scene
2. system extracts rewrite intent
3. AI creates a suggested child branch
4. judges score the revision
5. student or creator reviews and optionally opens a PR

## Tree Trimming

Branch growth must be actively managed.

The tree system should support:

- `visible`
- `hidden`
- `duplicate`
- `rejected`
- `promoted`
- `merged`

Trim logic should use:

- quality scores
- novelty scores
- clutter scores
- viewer signals
- creator policy

## Why This Is Hard

This is harder than ordinary content storage because the system must preserve:

- story semantics
- branch ancestry
- creator configuration provenance
- grounding references
- review evidence

while also allowing critique to become a structured revision path instead of only text comments.

without storing infinite full-story copies or every transient render forever.
