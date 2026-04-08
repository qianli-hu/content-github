# Content GitHub

One-week MVP for a Git-native text/manga story platform.

## Core Thesis

Git is not a metaphor here. It is the product model.

- stories live in repos
- stories are built from semantic commits
- users branch from any valid story point
- branches open PRs back to a target line
- AI and viewers help review, trim, merge, and promote branches
- story meaning is preserved through structured manifests
- renders may drift if semantics remain stable

## Early Wedges

### 1. Consumer Stories

Readers fork stories, create better branches, and propose PRs back to main or featured lines.

### 2. Creative Writing And Education

Students and writers turn abstract feedback into visible revisions.

- teacher or reviewer comments can spawn branches
- AI can expand critique into rewritten scenes
- feedback can become multi-scene prose or manga-style visualization
- the writer can compare original vs suggested branch vs merged revision

This is not a separate architecture.
It uses the same repo, commit, diff, PR, and merge model.

## Core Product Rules

- text + manga only
- no video
- no open-ended "build everything" scope
- one primary user action: `Fork from here`
- one primary system promise: semantic reproducibility from text + grounding images
- one primary infrastructure promise: Git-like history without story chaos

## Key Decisions

- GitHub is for code, not runtime story storage
- full text can be stored in full
- semantics are locked more strongly than renders
- exact pixels do not need to be immutable
- grounding packs and shot specs are first-class
- AI judges are part of the product, not just internal tooling
- the app should borrow VS Code's workflow model, but not its density or jargon
- the product needs two core surfaces: `Graph View` and `Canvas View`

## Docs

- [01-mvp.md](./docs/01-mvp.md)
- [02-architecture.md](./docs/02-architecture.md)
- [03-state-model.md](./docs/03-state-model.md)
- [04-quality-harness.md](./docs/04-quality-harness.md)
- [05-week-plan.md](./docs/05-week-plan.md)
- [06-creator-config.md](./docs/06-creator-config.md)
- [07-git-thesis.md](./docs/07-git-thesis.md)
- [08-storage-hosting.md](./docs/08-storage-hosting.md)
- [09-ui-ux.md](./docs/09-ui-ux.md)
- [10-implementation-handoff.md](./docs/10-implementation-handoff.md)
- [11-db-model.md](./docs/11-db-model.md)

## Schemas

- [story.schema.json](./schemas/story.schema.json)
- [scene.schema.json](./schemas/scene.schema.json)
- [fork.schema.json](./schemas/fork.schema.json)
- [pull-request.schema.json](./schemas/pull-request.schema.json)

## Examples

- [story.example.json](./examples/story.example.json)
- [fork.example.json](./examples/fork.example.json)
- [pull-request.example.json](./examples/pull-request.example.json)
