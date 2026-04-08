# Implementation Handoff

This doc is the shortest practical handoff for implementation.

## Product Surfaces

Build these in order:

1. `Graph View`
2. `Canvas View`
3. `Diff View`
4. `PR Review View`
5. `Creator Setup View`

For week one, only `Graph View` and `Canvas View` must feel real.

## Core User Stories

### Reader

- open a story repo
- inspect branch history in `Graph View`
- open one branch in `Canvas View`
- follow the branch sequentially through storyboard scene blocks
- fork from a selected scene

### Creator

- create or open a story
- configure with preset + reader profile + genre blend
- inspect or revise selected scenes
- open PRs and accept/reject them

### Reviewer / Teacher

- attach review comments to a scene or branch
- spawn a suggested revision branch from a comment

## Must-Build Data Model

These are the first implementation tables / models to define:

- `story_repos`
- `stories`
- `branches`
- `semantic_commits`
- `scene_manifests`
- `pull_requests`
- `reviews`
- `presets`
- `assets`

Minimum extra support tables if needed:

- `review_comments`
- `render_variants`

## Suggested Route / Screen Map

- `/repos`
- `/repos/:repoId`
- `/repos/:repoId/graph`
- `/repos/:repoId/branches/:branchId/canvas`
- `/repos/:repoId/pulls/:prId`
- `/repos/:repoId/stories/:storyId/setup`

## Screen Responsibilities

### Graph View

- show Git-style branch graph
- allow node hover storyboard previews
- allow opening a branch
- surface PR state

### Canvas View

- show one branch only
- no visible Git graph by default
- show sequential scene blocks
- each block should expose a 2x2 storyboard preview
- selected block opens scene inspector / actions

### PR Review View

- compare source and target branch
- show AI merge recommendation
- accept / reject / needs review

## Non-Negotiable Product Rules

- semantics are more stable than renders
- exact pixel identity is not required
- full text can be stored in full
- GitHub is only for code
- runtime history lives in Postgres
- assets live in blob storage
- AI judges gate publish / trim / PR suggestions

## Build Order

### Phase 1

- schemas and tables
- repo + story seed data
- `Graph View` shell
- `Canvas View` shell

### Phase 2

- branch creation from a selected scene
- semantic commit creation
- review scoring
- publish / hide decisions

### Phase 3

- PR creation
- PR decision flow
- comment-to-branch flow

## Biggest Risks

- overbuilding prose editing instead of storyboard canvas interaction
- making `Canvas View` feel like a document editor
- making `Graph View` feel like a concept diagram instead of a real Git graph
- allowing branch clutter to overwhelm usability

## Final Guidance

If there is ambiguity, optimize for:

- scene-first interaction
- visual clarity
- stronger Git semantics
- fewer but more legible controls
