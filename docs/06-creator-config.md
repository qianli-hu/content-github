# Creator Config

## Goal

Creators should shape generation through structured intent, not raw prompt engineering.

The design principle is:

**hide prompt complexity, expose creative control**

## Layered Config Model

### 1. Platform Base

Owned by the platform.

Contains:

- system prompts
- output formatting rules
- judge rubrics
- safety policy
- canon-protection defaults

Creators should not edit this directly.

### 2. Preset Templates

Reusable creative defaults.

Examples:

- `shojo-romance`
- `romance-mystery`
- `dark-noir`
- `school-comedy`
- `battle-fantasy`

Each preset includes:

- tone defaults
- pacing defaults
- narration defaults
- visual defaults
- branch defaults

### 3. Creator Overrides

The main UX layer.

Creators should be able to choose:

- reader profile
- primary genre
- optional secondary genre
- tone
- pacing
- dialogue density
- fork boldness
- panel style
- ending preference

### 4. Story Locks

Story-specific hard constraints.

Includes:

- canon rules
- character voice locks
- visual identity locks
- taboo plot moves
- must-preserve relationships

## Reader-Type Adaptation

Reader profile should be first-class.

Examples:

- teen
- josei
- thriller-heavy
- comfort-reader
- general audience

This should alter controlled parameters, not rewrite the whole prompt stack.

## Genre Blend Design

Creators should be able to blend two genres safely.

Examples:

- romance + mystery
- fantasy + comedy
- thriller + slice of life

Do not implement this as label concatenation.
Implement it as weighted behavioral controls.

Each genre should contribute to:

- conflict style
- pacing curve
- dialogue style
- clue density
- internal monologue allowance
- visual rhythm

## Ease-Of-Use Requirement

The creator should be able to configure a story in minutes.

Recommended flow:

1. choose a preset
2. choose reader type
3. choose genre blend
4. adjust 5-7 high-signal controls
5. preview a sample scene and a sample fork
6. save story config

## Preview Requirement

Every config change should show:

- one sample scene
- one sample fork
- one judge summary

This prevents blind configuration.

## Guardrails

- creators edit structured knobs, not core system prompts
- story locks override creator overrides
- creator overrides override preset defaults
- preset defaults override platform base defaults
- unsafe or incoherent combinations should be warned or blocked

## Failure Modes To Avoid

- prompt spaghetti
- confusing creator UX
- unstable genre blends
- accidental canon drift
- too many low-signal config controls

## Product Rule

Creators control creative intent.
The platform controls system reliability.
