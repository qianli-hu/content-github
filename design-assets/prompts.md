# Design Prompts

Remaining design prompts for `ContentGit`.

Current assumptions:

- `UX4.png` is the strongest `Graph View` reference
- `canvas2.png` is the strongest `Canvas View` reference
- the product is desktop-first
- `Graph View` shows repo/history logic
- `Canvas View` shows one branch sequentially

Recommended generation order:

1. Diff View
2. PR Review View
3. Scene Inspector
4. Creator Setup View
5. Review-to-Branch / Education View
6. Compare Branches Overview

---

## 1. Diff View

```text
Use case: ui-mockup
Asset type: product concept mockup

Primary request:
Create a high-fidelity desktop-first Diff View for "ContentGit", a git-native storytelling platform for text and manga stories. This screen compares two scene versions or two branch states and explains the semantic differences in a clear, premium way.

Scene/backdrop:
A premium desktop app window floating on a soft warm-white studio background.

Subject:
A professional compare screen with two visual scene/storyboard versions side by side and a semantic diff summary panel.

Style/medium:
Ultra-clean premium desktop software mockup, Apple-like restraint, professional, minimal, precise.

Composition/framing:
Straight-on desktop app view, centered, wide layout, strong grid, intentionally using desktop width.

Lighting/mood:
Calm daylight studio lighting, subtle glow, precise, modern, premium.

Color palette:
Warm white, ivory, soft gray, charcoal, slate blue, muted manga tones.

Materials/textures:
Matte UI surfaces, subtle glass, thin dividers, soft shadows, polished app surfaces.

Text (verbatim):
"ContentGit"
"Diff"
"main"
"feature/ending"
"Semantic Diff"
"Scene 4"
"Accept into branch"
"Open PR"

Constraints:
- show two scene versions side by side
- each side should include a 2x2 storyboard block and short scene summary
- one panel should show semantic differences such as tone, character state, scene purpose, canon impact, and shot changes
- this should feel like a premium compare tool, not a code diff page
- use structure and restrained accents to show changed vs preserved elements
- strong visual hierarchy, clean spacing, minimal clutter
- make the screen feel highly legible and decision-oriented
- visually consistent with UX4 and canvas2

Avoid:
- code diff styling
- GitHub-like red/green line diff layout
- excessive text
- cramped panels
- generic dashboard look
```

---

## 2. PR Review View

```text
Use case: ui-mockup
Asset type: product concept mockup

Primary request:
Create a high-fidelity desktop-first PR Review View for "ContentGit". This is the merge decision screen where a creator or reviewer decides whether to merge a branch into a target branch.

Scene/backdrop:
A premium desktop app window on a soft warm-white studio background.

Subject:
A refined pull request review screen with branch metadata, AI recommendation, semantic summary, merge preview, and clear decision controls.

Style/medium:
Ultra-clean premium desktop software mockup, Apple-like, minimal, structured, calm.

Composition/framing:
Straight-on desktop app view, centered, wide layout, strong spacing and alignment.

Lighting/mood:
Calm daylight studio lighting, subtle glow, premium, precise, modern.

Color palette:
Warm white, ivory, soft gray, charcoal, slate blue, muted accent colors.

Materials/textures:
Matte surfaces, subtle glass, thin dividers, gentle shadows.

Text (verbatim):
"ContentGit"
"Pull Request"
"feature/ending"
"main"
"AI Recommendation"
"Accept"
"Reject"
"Needs review"
"Semantic Summary"
"Merge Preview"

Constraints:
- this should feel like a high-trust decision screen
- show source branch and target branch clearly
- show AI recommendation with confidence and reasons
- show a semantic summary of what changes if merged
- show a compact preview of storyboard scenes from the source branch
- action buttons should be visible, elegant, and calm
- keep the screen minimal, premium, and desktop-first
- no code-review aesthetics
- consistent with the existing ContentGit visual system

Avoid:
- crowded review dashboard
- generic task manager look
- developer code UI
- too much visible prose
```

---

## 3. Scene Inspector

```text
Use case: ui-mockup
Asset type: product concept mockup

Primary request:
Create a high-fidelity desktop-first scene inspector view for "ContentGit", showing a selected storyboard scene inside the Canvas View. This should feel like the right-side detail system for one scene block.

Scene/backdrop:
A premium desktop app window on a soft warm-white studio background.

Subject:
A selected scene card with storyboard panels, short scene summary, shot notes, comments, AI actions, and branch metadata.

Style/medium:
Ultra-clean premium creative software mockup, Apple-like restraint, calm, precise.

Composition/framing:
Straight-on desktop app view focused on a selected scene area and a polished inspector.

Lighting/mood:
Soft daylight, premium, editorial-tech.

Color palette:
Warm white, ivory, soft gray, charcoal, slate blue, muted manga tones.

Materials/textures:
Matte UI, subtle glass, thin borders, gentle shadows.

Text (verbatim):
"ContentGit"
"Scene 4"
"Rewrite scene"
"Expand branch"
"Preview"
"Comments"
"Shot Notes"
"Metadata"

Constraints:
- show one selected scene as the main object
- include a 2x2 storyboard grid
- include a short summary and compact shot notes
- include right-side actions for rewrite, branch, preview, and PR-related actions
- show comments or review notes in a polished minimal way
- make this feel like a professional creative-tool inspector
- keep text concise and secondary to the storyboard
- visually align with canvas2

Avoid:
- document editor look
- excessive text density
- busy controls
- generic card UI
```

---

## 4. Creator Setup View

```text
Use case: ui-mockup
Asset type: product concept mockup

Primary request:
Create a high-fidelity desktop-first Creator Setup View for "ContentGit", showing how a creator configures a story using presets, reader profile, genre blend, tone, pacing, and visual style without raw prompts.

Scene/backdrop:
A premium desktop app window on a soft warm-white studio background.

Subject:
A structured setup/configuration screen for a new story, with preset selection, reader targeting, genre blend controls, and a live storyboard preview.

Style/medium:
Ultra-clean premium desktop software mockup, Apple-like and highly structured, minimal but informative.

Composition/framing:
Straight-on desktop app view, balanced form layout with a live preview area.

Lighting/mood:
Calm, precise, premium.

Color palette:
Warm white, ivory, soft gray, charcoal, slate blue, muted visual accents.

Materials/textures:
Matte surfaces, thin dividers, subtle glass, soft shadows.

Text (verbatim):
"ContentGit"
"Create Story"
"Preset"
"Reader Profile"
"Primary Genre"
"Secondary Genre"
"Tone"
"Pacing"
"Panel Style"
"Preview"
"Create Branch"

Constraints:
- clearly show that creators configure creative intent through structured controls, not prompts
- include dropdowns, segmented controls, and tasteful sliders
- include one compact live preview card with storyboard thumbnails
- make the screen feel premium, fast, and easy to understand
- use desktop space intentionally with strong alignment and spacing
- should look like a serious professional creation workflow
- match the ContentGit visual language

Avoid:
- prompt box as the dominant UI
- cluttered form design
- too many visible options
- dashboard analytics aesthetics
```

---

## 5. Review-to-Branch / Education View

```text
Use case: ui-mockup
Asset type: product concept mockup

Primary request:
Create a high-fidelity desktop-first review-to-branch view for "ContentGit", showing how a teacher or reviewer comment becomes a suggested revision branch with visible storyboard output.

Scene/backdrop:
A premium desktop app window on a soft warm-white studio background.

Subject:
A workflow screen where comments on a draft are transformed into AI-generated alternative scenes or storyboard revisions.

Style/medium:
Ultra-clean premium desktop software mockup, calm, thoughtful, educational but professional.

Composition/framing:
Straight-on desktop app view, centered, strong visual hierarchy.

Lighting/mood:
Calm, polished, intelligent.

Color palette:
Warm white, ivory, soft gray, charcoal, slate blue, muted educational/creative accents.

Materials/textures:
Matte UI, subtle glass, thin borders, gentle shadows.

Text (verbatim):
"ContentGit"
"Review"
"Comments"
"Suggested Branch"
"Teacher Note"
"Preview revision"
"Open PR"
"Accept suggestion"

Constraints:
- show one original scene and one suggested revision branch
- show a review comment that triggered the branch
- show a compact visual revision preview with storyboard panels
- this should make feedback feel visible and actionable
- make the interaction feel intelligent, elegant, and easy to understand
- should feel suitable for creative writing and education
- visually align with the rest of the product

Avoid:
- LMS dashboard look
- dense prose feedback wall
- generic comment thread UI
- clutter
```

---

## 6. Compare Branches Overview

```text
Use case: ui-mockup
Asset type: product concept mockup

Primary request:
Create a high-fidelity desktop-first branch comparison overview for "ContentGit", where a user compares multiple branch candidates for the same story moment or ending.

Scene/backdrop:
A premium desktop app window on a soft warm-white studio background.

Subject:
A comparison screen showing 2 to 3 branch candidates as premium storyboard cards, each with status, scene tone, quality, and merge potential.

Style/medium:
Ultra-clean premium desktop software mockup, Apple-like restraint, structured and highly legible.

Composition/framing:
Straight-on desktop app view, balanced multi-card comparison layout.

Lighting/mood:
Calm, premium, editorial-tech.

Color palette:
Warm white, ivory, soft gray, charcoal, slate blue, muted manga accents.

Materials/textures:
Matte surfaces, subtle glass, thin dividers, soft shadows.

Text (verbatim):
"ContentGit"
"Compare Branches"
"main"
"feature/ending"
"story/rewrite"
"Best fit"
"Compare"
"Open PR"

Constraints:
- show 2 or 3 branch cards side by side
- each card should include a compact storyboard preview and short metadata
- show which branch is official, featured, or strongest candidate
- make the decision logic easy to scan
- this should feel like comparing creative alternatives, not comparing code branches
- keep it clean, desktop-first, and premium
- consistent with UX4 and canvas2

Avoid:
- dashboard clutter
- developer diff UI
- excessive text
- weak hierarchy
```

---

## Suggested Shot List

If generating in order, do:

1. `Diff View`
2. `PR Review View`
3. `Scene Inspector`
4. `Creator Setup View`
5. `Review-to-Branch / Education View`
6. `Compare Branches Overview`

This order gives you:

- core workflow completeness first
- creator workflow second
- education wedge third
