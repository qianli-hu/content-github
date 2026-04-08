# UI / UX

## Design Goal

The app should feel professional, calm, and technically credible while being easier to understand than VS Code.

The target is:

- professional enough for creators, reviewers, and power users
- friendly enough for readers and students
- structured enough to make Git-native story editing legible

## Core Principle

Borrow workflow patterns from developer tools.
Do not borrow their cognitive burden.

## Product Shape

The UI should have two primary hero screens.

### 1. Graph View

Purpose:

- understand history
- inspect branches
- preview scenes
- see PRs
- understand merge and trim states

Graph View should feel like:

- a premium Git graph tool
- with scene cards and tiny storyboard previews
- not like reading code

Recommended structure:

- left or center: true Git-style branch graph
- middle: focused scene preview or selected branch summary
- right: PR and review context

### 2. Canvas View

Purpose:

- see the story in full
- trace branches visually
- inspect storyboard blocks
- revise a selected scene
- preview AI rewrites
- create semantic commits

Canvas View should feel like:

- a premium narrative canvas
- more like Lovart or a visual planning board
- more like Figma canvas logic than a text editor
- less like a document editor full of prose

Recommended structure:

- center: a scrollable or pannable canvas of scene blocks
- each scene block contains a 2x2 storyboard grid
- each block has a short title and short summary only
- branches split visually across the canvas
- right rail: selected scene inspector, AI actions, review comments, judge summary
- top bar: branch name, canvas mode, commit and PR actions

## What To Borrow From VS Code

- strong separation between history view and editing view
- tabs for open work contexts
- split diff mentality
- source-control flow
- command-like actions for commit, branch, and PR

## What To Simplify From VS Code

- no file explorer as the main frame
- fewer panes visible at once
- larger targets
- much less icon noise
- story vocabulary instead of code vocabulary where possible

## Terminology Strategy

Power users can understand:

- branch
- commit
- PR
- merge

But the rest of the UI should lean toward:

- scene
- branch
- revision
- compare
- publish
- propose merge

The product should translate Git concepts into story-native language without hiding the underlying logic.

## Graph View Interaction

Each node should represent a meaningful story point, not a random hash.

Hover should show:

- tiny 2x2 storyboard or manga preview
- one-line scene summary
- tone tags
- branch status

Do not let hover cards become giant tooltips.

## Canvas View Interaction

The main interaction panel should let a user:

- inspect the story through connected scene blocks
- open a selected scene block
- inspect or adjust shot directions
- preview or swap storyboard variants
- react to review comments
- preview AI rewrite
- commit revision
- open PR

This is the real working surface of the app.

## Visual Design Direction

The overall feel should be:

- Apple in restraint
- Linear in clarity
- VS Code in workflow structure
- editorial in the reading experience

Not:

- GitHub code page
- busy analytics dashboard
- consumer social app

## Default Layout Recommendation

### Graph View

- left: Git graph
- center: selected scene or branch preview
- right: PR and review panel

### Canvas View

- left: lightweight branch / scene navigator
- center: storyboard canvas with connected scene blocks
- right: selected scene inspector, AI actions, judge summary, and review controls

## UX Risk

The biggest UX risk is making a technically impressive product that still feels like a tool for developers only.

The fix is:

- scene-first interaction
- real whitespace
- fewer visible controls
- strong center panel hierarchy
- story previews everywhere Git concepts appear

## Key Correction

The main interaction surface should not be a prose-heavy editor.

It should be a visual canvas where:

- each scene is a modular storyboard block
- each block can show a 2x2 preview
- users can trace the branch through the whole story
- text exists, but as summary and support, not as the dominant visual object
