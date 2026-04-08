# MVP

## Goal

Ship a version in one week that proves:

1. users want to fork a story instead of only consuming it
2. creators can configure multiple stories quickly with presets
3. AI can judge branch quality reliably enough to gate publish and PR decisions
4. semantic commits plus grounding packs are enough to keep story identity stable
5. the Git layer makes branching and merge manageable instead of chaotic
6. the UI can make Git-native story editing feel professional without feeling like a code editor

## What We Are Building

A mobile-first web app for Git-native text/manga stories.

The product should center on two views:

- `Graph View`: inspect history, branches, PRs, and scene previews
- `Canvas View`: visually trace the story, inspect storyboard blocks, rewrite scenes, and manage branch flow

Users can:

- read a story as text plus manga panels
- branch from any valid scene boundary
- request a rewrite from that point
- publish a child branch
- browse a trimmed version tree
- open a PR back to a main or featured branch

Creators can:

- manage multiple active story repos
- configure each story with presets instead of raw prompts
- define canon, grounding packs, and story locks
- review flagged branches and PRs
- accept, reject, or feature branches

Reviewers and teachers can:

- comment on a branch or commit
- spawn a suggested revision branch from feedback
- let AI expand feedback into rewritten scenes
- turn abstract critique into visible prose or manga-style alternatives

Operators can:

- tune the quality harness
- calibrate judge reliability
- inspect branch trim decisions
- debug drift and merge failures

## Hard Constraints

- text + manga only
- no video generation
- no real-time multiplayer
- no full autonomous story growth engine in week one
- no full creator economy in week one
- no RLHF training pipeline in week one

## Essential Ideas We Keep

### 1. Git is the system model

The core objects are:

- repo
- branch
- semantic commit
- diff
- PR
- merge
- tag

This is the backbone of the product, not presentation.

The UI should borrow Git workflow from developer tools, but translate it into story language and scene-first interaction.

### 2. AI quality is governed, not trusted

Generation never ships raw. Every branch goes through:

- preflight validation
- generation
- AI judging
- repair or rejection
- publish, hide, or escalate

### 3. State is semantic first

Each story point should be reproducible from:

- full text
- semantic manifest
- shot specs
- grounding packs
- generation config

The system does not need exact pixel or wording identity.
It needs stable scene meaning.

### 4. Render drift is acceptable

Small wording drift or image drift is fine if:

- canon facts stay stable
- character identity stays stable
- emotional shape stays stable
- scene purpose stays stable

### 5. Trees must stay trim

Forking is useful only if branch growth stays readable.

The platform should:

- reject weak branches
- hide duplicates
- trim clutter
- prefer PR merges for clearly superior branches
- let AI and viewers help demote weak branches

### 6. Creator config must stay easy

Creators should be able to control:

- reader type
- primary and secondary genre
- tone
- pacing
- visual style
- branch boldness

without editing raw prompts.

### 7. The product must feel simpler than VS Code

Borrow from VS Code:

- clear mode switching
- split views
- tabs
- diff mentality
- commit / PR flow

Do not borrow:

- file-tree complexity
- dense chrome
- tiny controls
- developer jargon in the primary reading flow
- code-editor visual heaviness

The product should feel like:

- Linear in clarity
- Apple in restraint
- VS Code in workflow discipline
- a visual creative canvas in the center panel

### 8. Feedback should become visible

One strong use case is creative writing and education.

Instead of comments like:

- this scene lacks tension
- the motivation is unclear
- show, don't tell

the system should allow feedback to become:

- a suggested branch
- a rewritten scene
- an expanded multi-scene revision
- an optional manga-style visualization

This makes critique easier to learn from than abstract notes alone.

## User Flow

1. Open a story repo.
2. Browse history in `Graph View`.
3. Open a branch in `Canvas View`.
4. Trace the story through connected storyboard scene blocks.
5. Select a scene block and inspect or revise it.
6. Hit `Fork from here` or revise the current branch.
7. System builds a semantic child commit candidate.
8. AI judges score quality and consistency.
9. If accepted, publish as a child branch.
10. If the branch is strong enough, open a PR.
11. Creator, operator, or policy accepts or rejects the PR.
12. Trim rules keep the tree readable.

## Education / Writing Workflow

1. Student uploads a draft or scene.
2. Teacher leaves comments.
3. Each comment can spawn a suggested branch.
4. AI expands the branch into revised prose or manga-like visualization.
5. Student compares original, suggested branch, and merged version.
6. Student accepts, rejects, or partially adapts the PR.

## Success Criteria

- branch preview generated in under 30 seconds
- publishable child branch in under 2 minutes
- at least 80% of AI-accepted branches pass human spot-check
- at least 90% of AI-accepted branches preserve locked canon facts
- AI judges are directionally aligned with human publish/reject decisions
- creators can set up a story config in minutes
- PR flow works end to end
- branch view remains readable after repeated forks
- canvas view feels like a real working surface, not a code editor disguised as a story app
- critique-to-branch flow is understandable and demoable

## Non-Goals For Week One

- full future-episode auto-propagation
- collaborative multi-user editing on the same branch
- monetization
- recommendation system
- large-scale asset optimization
