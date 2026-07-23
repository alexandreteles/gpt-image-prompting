# Rewrite and Improve Existing Prompts

Use this reference when the user supplies a GPT Image prompt and asks to improve, optimize, clean up, or rewrite it. Preserve intent and workflow exactly; improve control, not merely length.

## Contents

- [Audit the source prompt](#audit-the-source-prompt)
- [Rebuild it in controllable order](#rebuild-it-in-controllable-order)
- [Convert diffusion-style negative prompts](#convert-diffusion-style-negative-prompts)
- [Validate the rewrite](#validate-the-rewrite)
- [Worked rewrite: four-view character turnaround](#worked-rewrite-four-view-character-turnaround)

## Audit the source prompt

1. Extract the operation, deliverable, intended use, canvas, aspect ratio, output count, source-image roles, required content, literal text, and style.
2. Treat the requested workflow as non-negotiable. Preserve the canvas, aspect ratio, number of outputs, panel inventory, content, and single-pass or iterative mode unless the user explicitly authorizes a change.
3. Separate mutable details from invariants. Expand vague consistency requests into exact traits that must stay fixed.
4. Identify ambiguity, contradiction, duplicated wording, non-observable praise, missing spatial relationships, and dense content without a page map.
5. Keep unknown creative facts as descriptive placeholders. Do not invent character, product, brand, or story details. Ask only when a missing choice prevents a useful prompt.
6. Distinguish prompt content from generation settings. Preserve orientation in the prompt, but express actual size and quality with the tool or API instead of relying on `ultra-HD`.
7. For an input image, assign an index and role. State which identity, layout, content, or style traits may transfer and which must not.

For a dense single image, optimize within that image. Group related content, assign a strict grid and reading order, allocate larger regions to identity-critical views, reserve bounded regions for text and supporting objects, and remove unrequested decoration. Never reduce, split, omit, or defer requested content.

## Rebuild it in controllable order

Use short labeled sections:

1. `Goal` — name the artifact and production use.
2. `Background and layout` — define the canvas, exact counts, reading order, placement, relative sizes, margins, baselines, and alignment.
3. `Subject anchor` — describe the subject once and list identity, proportions, construction, palette, or branding invariants.
4. `Required content` — assign one concrete purpose, angle, crop, and pose to each region.
5. `Visual treatment` — specify medium, materials, textures, lighting, color, and only useful quality cues.
6. `Exact text` — quote every allowed label or value, with occurrence count and placement. Omit the section if no text is wanted.
7. `Constraints` — retain concise, scoped exclusions that prevent a likely failure or unauthorized addition.

Replace prestige language with visible properties. Translate `professional`, `AAA quality`, `high-end`, or `cinematic detail` into readable silhouettes, coherent construction, realistic material response, controlled lighting, clean spacing, or another observable result.

## Convert diffusion-style negative prompts

Do not preserve a detached `Negative prompt:` keyword list as if it were a separate control channel. Fold its intent into the main prompt. State the desired visible result or invariant first, then add a scoped exclusion only when it closes a real loophole. Explicit exclusions remain useful; unstructured failure vocabulary is the problem.

| Raw concern | Rewrite as |
| --- | --- |
| inconsistent face; different person | Define one canonical identity and repeat its fixed face, age, hair, skin, eye, mark, and proportion traits |
| changing or mismatched outfits | Define each canonical outfit once; keep its construction, layers, materials, colors, fasteners, and side-specific details fixed within its views |
| duplicated or missing views | State the exact panel count, reading order, and one unique named view per region |
| cropped feet | Require every full-body figure to remain inside its panel from head to toe, including footwear and outer margin |
| distorted anatomy; extra limbs or fingers | Require neutral readable poses and anatomically coherent limbs and hands; add `no extra or fused anatomy` only as a closing constraint |
| glamour or action poses | Require neutral reference poses, level gaze, balanced weight, and relaxed arms |
| environmental backgrounds | Name the allowed background, such as a uniform seamless white studio field |
| random or illegible text | Supply exact quoted labels and values, or require no text, labels, logos, or watermark |

Resolve conflicting negatives instead of retaining both. For example, express cinematic science-fiction through silhouette, costume construction, and materials while keeping character-sheet lighting neutral and descriptive.

## Validate the rewrite

- Retain every original requirement and workflow constraint without inventing subject facts.
- Give every count, view, label, and region one unambiguous location and purpose.
- Replace bare `consistent` language with named global invariants and, when variants are intentional, invariants scoped to each variant.
- Specify framing, pose, gaze, crop, scale, and object interaction where people appear.
- Resolve style, lighting, background, exact-text, and layout conflicts.
- Convert every useful negative-list item and discard only duplication or irrelevant failure vocabulary.
- Remove filler that does not change an observable result.
- When executing, use high quality for dense sheets, small labels, faces, hands, and fabric detail; inspect the result and refine one discrepancy at a time.

## Worked rewrite: four-view character turnaround

Replace the bracketed character fields before generation. If a layout image is supplied, prepend: `Image 1 is a layout reference only. Use its relative view sizes and left-to-right arrangement; do not transfer its person, clothing, insignia, text, or background.`

```text
Goal:
Create exactly one high-resolution, high-detail, photorealistic 16:9 landscape character-turnaround sheet for professional cinematic science-fiction film or game visual development. Present one original character as a neutral production reference, not an environmental scene.

Background and layout:
Use a uniform seamless pure-white studio background. Organize exactly four clean, non-overlapping zones in one horizontal row, read left to right. Make the chest-up portrait the largest zone at the left, approximately one-third of the canvas width. Divide the remaining width evenly among the three full-body views. Use clean white gutters and outer margins. Align the full-body figures to the same floor line, camera height, and apparent body scale.

Character anchor:
Character: [AGE; GENDER PRESENTATION; FACE SHAPE AND FEATURES; SKIN TONE; EYE COLOR; HAIRSTYLE AND FACIAL HAIR; HEIGHT; BODY TYPE; IDENTIFYING MARKS].
Canonical costume: [COMPLETE SILHOUETTE; GARMENTS; CONSTRUCTION; MATERIALS; COLORS; FOOTWEAR; ACCESSORIES; SCI-FI HARDWARE].
Depict the same exact identity and costume in all four zones. Keep facial geometry, apparent age, skin tone, eyes, hair, marks, height, build, limb proportions, costume silhouette, seams, pockets, closures, materials, colors, footwear, accessories, and every asymmetric detail unchanged from angle to angle.

Required views:
1. Left: large chest-up front portrait at eye level, neutral expression and direct gaze; show the full head, shoulders, and upper chest with margin.
2. Center-left: full-body exact front view, neutral standing reference pose, gaze straight ahead.
3. Center-right: full-body exact side profile facing right, matching the front view's stance and scale.
4. Right: full-body exact back view, matching the same stance and scale.
Keep every full-body figure completely inside the canvas from head to toe, including hands and footwear; allow only natural self-occlusion in the exact side view. Use upright neutral poses, arms relaxed slightly away from the torso, naturally open hands, straight legs, balanced weight, and an eye-level reference-camera perspective with minimal distortion.

Visual treatment:
Use photorealistic anatomy and natural proportions, realistic skin and hair, visible fabric weave, coherent tailoring and seams, and physically plausible textile, leather, metal, and polymer response. Use soft broad naturalistic studio lighting, neutral white balance, restrained contrast, sharp focus across the sheet, and soft floor-contact shadows. Express grounded cinematic science-fiction through silhouette, functional costume construction, materials, and equipment—not dramatic scenery, haze, or heavy color grading.

Constraints:
Include exactly four depictions of one character and exactly the requested four angles. Use anatomically coherent bodies and natural hands; no extra or fused anatomy. Do not crop any full-body view. Do not add duplicate or partial views, extra people, action or glamour poses, props, scenery, decorative frames, text, labels, unrequested insignia or logos, or watermarks.
```

When executing with `gpt-image-2`, prefer a currently supported 16:9 landscape size and set image quality to high when the available host tool or API exposes that control. Keep execution settings outside the creative prompt and verify current API constraints.
