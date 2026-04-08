# One-Week Plan

## Objective

By the end of seven days, a creator and a reader should be able to:

- configure a story with presets
- read a seeded text/manga branch
- fork from a story point
- generate a reviewed child branch
- inspect semantic diffs
- open a PR to a target branch
- see AI trim and merge recommendations
- turn one review comment into a suggested branch
- switch between Graph View and Canvas View

## Day 1

- set up app shell
- define database tables
- finalize schemas
- define preset model
- define semantic commit and scene manifest model
- seed two demo stories in one repo

## Day 2

- build repo selector
- build Graph View shell
- build Canvas View shell
- build `Fork from here` composer
- build basic version tree
- build creator preset/config form

## Day 3

- implement config inheritance
- implement semantic commit creation
- implement scene manifest persistence
- implement grounding pack references
- generate text output from a parent commit
- build center storyboard canvas panel

## Day 4

- implement AI judges
- add preflight rules
- add repair loop
- add visibility and trim scoring
- store review evidence

## Day 5

- add shot spec support
- add grounding-pack-aware manga panel metadata
- support render variants using existing refs or light generation
- allow preferred render selection
- add hover storyboard preview in Graph View

## Day 6

- build PR screen
- build operator review screen
- build basic review-comment-to-branch flow
- build audit log
- wire merge decisions
- tune thresholds

## Day 7

- polish demo stories
- run 20-30 branch attempts
- collect judge disagreements
- tighten manifests and prompts
- record end-to-end demo

## Demo Script

1. Open a repo with two active stories.
2. Show Graph View with branch history and hover storyboard preview.
3. Open Canvas View for one branch.
4. Show creator config using presets and reader targeting.
5. Trace the story across connected storyboard blocks.
6. Select one scene block and fork from that point.
7. Show semantic diff and judge scores.
8. Publish the child branch.
9. Open a PR to the main branch.
10. Show AI recommendation and final decision.
11. Show that semantics are stable even if render details differ.
12. Show trim logic hiding a weak duplicate branch.
13. Show one comment becoming a visible revision branch.

## Must-Have Tables

- `story_repos`
- `stories`
- `branches`
- `semantic_commits`
- `scene_manifests`
- `presets`
- `pull_requests`
- `reviews`
- `assets`

## Fastest Acceptable Compromises

- start with curated presets only
- use one operator account for review
- use static or lightly edited panel refs
- keep future-episode propagation manual
- use simple viewer hide votes for trim input
- support one basic reviewer role for education demo

## Risks

- scene manifests too loose
- judge models too weak
- config UX too complex
- branch sprawl too high
- merge semantics too ambiguous
- grounding packs too thin
- comment-to-branch intent extraction too weak
- Canvas View too close to a document editor instead of a visual narrative workspace

## Day-7 Definition Of Done

- demoable end-to-end flow works
- accepted branches have persisted review evidence
- semantic commits are auditable
- PR decisions are auditable
- story config provenance is auditable
