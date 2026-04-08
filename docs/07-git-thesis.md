# Git Thesis

## Why Git Matters

The product should borrow Git's strengths directly.

## Git Characteristics To Borrow

- immutable ancestry
- cheap branching
- explicit commits
- diffs
- PRs
- merge
- tags
- revert
- provenance

## Mapping To Story Product

- `repo` -> story workspace
- `branch` -> storyline
- `commit` -> semantic commit
- `diff` -> semantic story delta
- `PR` -> proposal to improve a target line
- `merge` -> accepted storyline integration
- `tag` -> official or featured ending
- `revert` -> rollback to prior canon
- `blame` -> who or what changed this branch

## How We Improve On Git

Plain Git is text-structural.
This product must be story-semantic.

We should add:

- semantic diffs instead of line diffs
- AI review built in
- story-aware conflict detection
- branch trimming
- audience-weighted PR signals
- multiple canon states like `official`, `featured`, `community favorite`
- critique-to-branch workflows for learning and revision
- a UI abstraction layer that keeps Git logic while hiding developer-tool complexity

## The Most Important Difference

Git freezes bytes.
ContentGit should preserve meaning.

So:

- semantics should be much more stable than renders
- exact output bytes should not be the core identity
- render variants should remain swappable if story meaning is preserved

## UX Consequence

The product should not expose Git the way a code host does.

Instead:

- Graph View should expose history visually
- Canvas View should expose story work directly
- diffs should be semantic and scene-based
- PRs should feel like proposing a better version of a story, not merging files

## Why This Is The Moat

Lots of products can generate content.
Far fewer can manage:

- branching
- review
- merge
- provenance
- reproducibility
- trimming
- educational revision loops

at the story-semantic level.
