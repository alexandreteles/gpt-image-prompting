# Create Prompts from Requests and Descriptions

Use this reference when the user provides an idea, specification, prose description, or desired result rather than a finished prompt. Translate the request into a production-ready GPT Image prompt without changing the requested deliverable or workflow.

## Contents

- [Build a requirement ledger](#build-a-requirement-ledger)
- [Resolve ambiguity without changing scope](#resolve-ambiguity-without-changing-scope)
- [Convert exclusions in place](#convert-exclusions-in-place)
- [Construct the prompt](#construct-the-prompt)
- [Optimize dense single-image layouts](#optimize-dense-single-image-layouts)
- [Worked construction: detailed character reference sheet](#worked-construction-detailed-character-reference-sheet)

## Build a requirement ledger

Extract these fields before drafting:

| Field | Capture |
| --- | --- |
| Deliverable | Artifact type, intended use, number of outputs, generation or edit |
| Canvas | Orientation, aspect ratio, background, margins, reading order |
| Required content | Exact section, panel, view, object, and occurrence counts |
| Subject anchor | Identity, anatomy, proportions, construction, palette, persistent details |
| Allowed variation | Pose, expression, view angle, outfit, environment, or state changes |
| Visual treatment | Medium, materials, texture, lighting, color, focus, polish |
| Literal text | Exact headings, labels, values, casing, placement, occurrence count |
| Constraints | Required visible states, invariants, scoped exclusions, forbidden additions |

Mark each fact as fixed, variable, or unknown. Preserve unknown subject facts as bracketed placeholders instead of inventing them. Retain placeholders when returning a reusable template, but resolve them before image generation unless the brackets are intended to appear literally.

## Resolve ambiguity without changing scope

- Treat the requested aspect ratio, output count, panel inventory, and workflow as hard requirements.
- Resolve contradictions by scoping invariants. Identity traits can remain global while clothing construction remains fixed within each intentionally different outfit.
- Turn `balanced layout` into rows, columns, band heights, gutters, margins, baselines, and relative scale.
- Turn `consistent character` into a canonical identity block with named immutable traits.
- Turn quality adjectives into anatomy, material, surface, lighting, and focus cues that can be inspected.
- Convert negative-prompt lists into positive visible targets plus concise exclusions inside the relevant section.
- Ask only when a missing choice makes the prompt unusable. Otherwise retain a clear placeholder and deliver a fillable prompt.

Do not solve complexity by changing the user's workflow. Keep every requested element and optimize its location and hierarchy within the requested image.

## Convert exclusions in place

Do not copy a diffusion-style `Negative prompt:` block into the result. Preserve its useful intent inside the main prompt:

- Convert identity failures into a global canonical identity lock.
- Convert missing or duplicate content into exact counts, unique named cells, and fixed reading order.
- Convert cropping failures into complete framing instructions with head, hands, legs, and footwear inside each relevant cell.
- Convert unwanted poses or backgrounds into the required neutral pose and named background, followed by a short scoped exclusion.
- Convert random text into an exact quoted text inventory with occurrence counts and a ban on all unlisted characters.
- Convert anatomy failures into observable pose and hand requirements, then retain `no extra or fused anatomy` only as a closing constraint.

Keep useful exclusions; remove only repetition and ambiguous failure keywords.

## Construct the prompt

Write labeled sections in this order:

```text
Goal: [artifact, use, output count, canvas].
Background and page system: [field, grid, hierarchy, spacing, reading order].
Subject anchor: [single canonical description and global invariants].
Required sections: [every section, exact contents, views, crops, poses, labels].
Variant anchors: [outfit/state-specific descriptions and local invariants].
Visual treatment: [medium, materials, anatomy, light, color, focus].
Exact text: [complete quoted inventory; forbid unlisted text].
Constraints: [complete framing, uniqueness, anatomy, exclusions].
```

After the prompt, provide generation settings only when useful. Keep model, size, quality, and background parameters outside the creative prompt.

## Optimize dense single-image layouts

1. Count every visual module before allocating space.
2. Group related modules into full-width horizontal bands or a named grid.
3. Give identity-critical faces and primary silhouettes the largest useful cells.
4. Use one canonical subject description instead of repeating slightly different prose in every panel.
5. Use exact panel labels and minimal copy; forbid all unlisted text.
6. Define section percentages or relative proportions that cover the whole page without overlap.
7. State exact counts twice when useful: once in the page inventory and once in the final constraints.
8. Require a uniform background, thin dividers, shared baselines, and consistent view scale to reduce visual competition.
9. Use high quality when executing dense layouts with faces, hands, fabric, gear, and small labels.

## Worked construction: detailed character reference sheet

Fill every bracketed value before generation.

```text
Goal:
Create one high-resolution 9:16 vertical professional character reference sheet for [CHARACTER NAME], [AGE], [ROLE], [HEIGHT], [BODY TYPE]. Include all 27 requested character depictions plus the accessory, equipment, footwear, palette, and information regions on the same single page.

Background and page system:
Use a uniform seamless pure-white background, narrow outer margins, clean white gutters, and thin light-gray horizontal section dividers. Build one top-to-bottom page with seven full-width bands, measured within the usable page area:
1. Character information — top 5%.
2. Identity views — next 10%.
3. Facial expressions — next 15%.
4. Primary work outfit — next 17%.
5. Casual outfit — next 17%.
6. Specialized outfit — next 17%.
7. Body, gear, footwear, and palette — bottom 19%.
Keep every panel inside its assigned band with no overlap. Use consistent alignment, compact exact labels, and an orderly left-to-right reading sequence inside each row.

Canonical character identity:
[FACE SHAPE AND FEATURES; SKIN TONE; EYE COLOR; HAIRSTYLE; HAIR COLOR; FACIAL HAIR; SCARS OR MARKS; BODY PROPORTIONS; POSTURE; OTHER PERMANENT TRAITS].
The same exact person appears in all 27 depictions. Keep apparent age, facial geometry, skin tone, eyes, hair, scars, height, build, limb proportions, hand anatomy, and all permanent traits identical. Viewing angle, expression, clothing, and equipment may change only where their named bands or mappings specify.

Supporting item anchors:
- Persistent personal accessories: [LIST EACH ITEM, EXACT DESIGN, MATERIALS, WORN LOCATION, SIDE, AND THE OUTFITS OR PANELS WHERE IT APPEARS; OR NONE].
- Professional equipment: [LIST EACH ITEM, DESIGN, MATERIALS, SCALE, AND THE OUTFIT OR PANEL WHERE IT IS WORN OR CARRIED; OR NONE].
- Footwear options: [LIST EACH OPTION, CONSTRUCTION, MATERIALS, COLORS, AND ITS OUTFIT OR PANEL ASSIGNMENT].
Keep every supporting item's design and placement identical wherever its mapping requires it. Do not move an item to an unassigned outfit or panel.

Band 1 — character information:
Create one compact left-aligned information panel containing the supplied name, age, height, role, personality, and key traits. Keep the hierarchy clean and the values large enough to read.

Band 2 — identity views:
Show exactly four equal head-and-shoulder cells in one row, left to right: front, three-quarter, exact side profile, and back of head. Use the same neutral expression, head scale, camera distance, primary-outfit neckline, hair construction, and lighting. Change only the viewing angle.

Band 3 — facial expressions:
Show exactly six equal head-and-shoulder cells in a two-row, three-column grid, read left to right and top to bottom: neutral, focused, concerned, angry, soft smile, and tired. Use a straight-front head angle, matching crop, head scale, camera distance, hairstyle, primary-outfit neckline, and lighting. Change only the facial expression.

Band 4 — primary work outfit:
Canonical outfit: [FULL PRIMARY CLOTHING DESCRIPTION].
Show exactly five equal full-body views, left to right: front, three-quarter front, exact side, three-quarter back, and back. Keep this outfit's silhouette, garment layers, seams, closures, materials, colors, wear, footwear, accessories, and side-specific details identical across all five views.

Band 5 — casual outfit:
Canonical outfit: [FULL CASUAL CLOTHING DESCRIPTION].
Show exactly five equal full-body views in the same order and at the same scale: front, three-quarter front, exact side, three-quarter back, and back. Keep this outfit's complete construction and styling identical across its five views.

Band 6 — specialized outfit:
Canonical outfit: [FULL SECONDARY CLOTHING DESCRIPTION].
Show exactly five equal full-body views in the same order and at the same scale: front, three-quarter front, exact side, three-quarter back, and back. Keep this outfit's complete construction, equipment placement, materials, and styling identical across its five views.

Full-body pose rules for Bands 4–6:
Show every figure completely from head to toe with hands and footwear inside its cell and a clear outer margin. Use neutral upright reference poses, level gaze, balanced weight, arms relaxed slightly away from the torso, naturally open hands, consistent camera height, minimal perspective distortion, and a shared floor line within each band. Allow only natural self-occlusion in exact side views.

Band 7 — body, gear, footwear, and palette:
Reserve the left third for exactly two small full-body physical references, front and back, wearing the same plain fitted neutral clothing; preserve canonical anatomy and proportions. Use the center and right areas for isolated versions of every item defined under Persistent personal accessories, Professional equipment, and Footwear options. Size the catalog grid dynamically to the exact supplied item count; show every item once, fully visible and isolated, without inventing additional items. Match each isolated item's construction, materials, colors, and side-specific details to its worn version. Place a thin full-width character color-palette strip along the bottom, ordered from canonical skin, hair, and eye colors through primary, casual, specialized, equipment, footwear, and accent colors.

Depiction accounting:
4 identity views + 6 expressions + 5 primary-outfit views + 5 casual-outfit views + 5 specialized-outfit views + 2 body-reference views = exactly 27 depictions of the same character. Isolated accessories, equipment, footwear, swatches, and the information panel do not count as character depictions.

Exact text:
Use compact black sans-serif type and render only the following supplied text:
- Once in Band 1: "[CHARACTER NAME]", "AGE: [AGE]", "HEIGHT: [HEIGHT]", "ROLE: [ROLE]", "PERSONALITY: [PERSONALITY]", and "KEY TRAITS: [KEY TRAITS]".
- Section headings, once each: "IDENTITY VIEWS", "FACIAL EXPRESSIONS", "PRIMARY WORK OUTFIT", "CASUAL OUTFIT", "SPECIALIZED OUTFIT", "BODY REFERENCE", "ACCESSORIES AND EQUIPMENT", "FOOTWEAR", and "CHARACTER COLOR PALETTE".
- Identity labels, once each in Band 2: "FRONT", "THREE-QUARTER", "SIDE PROFILE", and "BACK OF HEAD".
- Expression labels, once each in Band 3: "NEUTRAL", "FOCUSED", "CONCERNED", "ANGRY", "SOFT SMILE", and "TIRED".
- Outfit labels, once under each of Bands 4, 5, and 6: "FRONT", "THREE-QUARTER FRONT", "SIDE", "THREE-QUARTER BACK", and "BACK".
- Body-reference labels, once each in Band 7: "FRONT" and "BACK".
Place every label directly with its corresponding view. Do not render text or numeric values beyond this whitelist and the substituted placeholder values. Add no pseudo-text, logos, or watermarks.

Visual treatment:
Use highly realistic production character concept art with anatomically accurate proportions, consistent facial structure, realistic skin and hair, accurate natural hands, detailed fabric weave, coherent tailoring, physically plausible leather, metal, textile, and polymer materials, and sharp equipment construction. Use soft neutral studio lighting, neutral white balance, restrained contrast, consistent illumination across every section, sharp focus, and subtle contact shadows. Keep the page clean, technical, and production-ready rather than dramatic or promotional.

Constraints:
Include exactly one page, exactly 27 depictions of the same character, exactly the named views and expressions, all three complete outfit turnarounds, both body references, all specified accessories, professional equipment, footwear options, palette, and information panel. Do not omit, merge, substitute, duplicate, or reorder any requested view. Preserve identity globally and preserve clothing construction within each outfit band; the three intentional outfits and plain body-reference clothing may differ from one another. Use anatomically coherent limbs and hands with no extra or fused anatomy. Keep every full-body figure uncropped. Do not add action or glamour poses, environmental scenery, colored backgrounds, decorative graphics, unlisted text, illegible filler, unrelated props, extra people, logos, or watermarks.
```

When executing with `gpt-image-2`, prefer a currently supported 9:16 portrait size and set image quality to high when the available host tool or API exposes that control. Keep execution settings outside the creative prompt and verify current API constraints.
