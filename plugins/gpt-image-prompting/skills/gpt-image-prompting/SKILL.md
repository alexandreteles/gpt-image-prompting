---
name: gpt-image-prompting
description: Create, rewrite, and troubleshoot production-ready prompts for OpenAI GPT Image generation and editing models. Use when an agent needs to turn a request, description, or creative brief into a new image prompt; improve, optimize, clean up, or rewrite a user-supplied prompt; write a precise image edit, identity-preserving edit, or multi-image composite; control composition, photorealism, typography, layout, or invariants; or apply OpenAI Cookbook patterns for infographics, ads, logos, UI mockups, diagrams, products, people, comics, and consistent story art.
---

# Prompt GPT Image Models

Build clear, controllable prompts for image generation and editing. Apply the universal workflow below, then load only the reference files that match the requested artifact or edit.

## Follow the workflow

1. Classify the operation as generation, single-image editing, multi-image compositing, or iterative continuation.
2. Identify the deliverable, intended use, audience, required content, source images, literal text, and desired aspect ratio or canvas.
3. Separate requirements into what to create or change and what must remain invariant.
4. If the user asks to write or improve a prompt, read the matching prompt-authoring reference first. Then read the matching use-case reference when one applies. For direct image work, read only the matching use-case reference. Read more than one only for a genuinely hybrid request.
5. Draft a clean base prompt in this order: background or scene, subject and action, important visual details, then constraints. For a complex request, use short labeled sections rather than one dense paragraph.
6. If executing the request, pass the constructed prompt to the available image-generation or image-editing tool while following that tool's input-image rules. If the user requested prompt text only, return the prompt without invoking image generation.
7. Evaluate the result against the explicit requirements. Refine with one focused change at a time and repeat all critical invariants on every edit.

Do not load every reference or combine their templates indiscriminately. Use the smallest set that covers the task.

## Apply the prompting fundamentals

- State the intended artifact and use, such as an ad, UI mockup, infographic, catalog image, or illustration. This establishes the expected visual conventions and polish.
- Prefer a maintainable, skimmable prompt over any supposedly optimal syntax. Plain prose, labeled briefs, compact tags, and JSON-like structures all work when intent and constraints are unambiguous.
- Describe observable properties: medium, materials, shapes, textures, framing, viewpoint, perspective, lighting, mood, and element placement. Add only quality cues that change the result.
- Say `photorealistic` explicitly when realism is required. Use camera and lens language as shorthand for look and composition, not as a guarantee of exact optical simulation.
- For wide, low-light, rainy, neon, or strongly atmospheric scenes, describe scale, physical surfaces, atmosphere, and color together so mood does not replace believable detail.
- Specify layout relationships, such as subject position, negative space, logo placement, reading order, and panel geometry.
- For people, specify scale, crop or visible body framing, pose, gaze, and physical interaction with objects. For identity-sensitive edits, lock face, features, skin tone, body shape, hair, expression, pose, and proportions as applicable.
- For preservation-heavy edits, use a surgical delta: say `change only ...`, enumerate what to preserve, and end with `keep everything else unchanged`. Include geometry, layout, crop, camera angle, lighting, color treatment, labels, and surrounding objects when they matter.
- For transformative edits, state the intended transformation, the properties allowed to change, and the selected invariants separately. Do not use `keep everything else unchanged` when the new scene or rendering necessarily changes most of the image.
- Put literal in-image copy in quotes. Require verbatim rendering; specify typography, color, placement, and occurrence count; forbid extra text. Spell an unusual name letter by letter when useful.
- For multiple inputs, identify every image by index and role. State which image controls the base composition, which element moves, where it goes, and how scale, perspective, lighting, occlusion, and shadows should match.
- Start with a simple prompt and iterate. Use one-change follow-ups such as `make the light warmer`, then restate invariants if any detail begins to drift.

## Use these base prompt shapes

For generation:

```text
Goal: Create [deliverable] for [audience/use].
Scene/background: [setting and context].
Subject/action: [main content and spatial relationships].
Visual treatment: [medium, materials, textures, mood].
Composition/lighting: [canvas, framing, viewpoint, placement, light].
Exact text/data: "[literal content]" [typography and placement].
Constraints: [required details, exclusions, originality, no extra text].
```

For precision editing or compositing:

```text
Inputs:
- Image 1: [base image and role].
- Image 2: [reference or donor and role].

Goal: [single clear edit].
Change only: [editable elements and permitted transformations].
Preserve: [identity, geometry, layout, crop, lighting, labels, background].
Integration: [scale, perspective, contact, occlusion, shadows, color temperature].
Exact text: "[literal content]" [only when needed].
Constraints: [no additions, no collateral edits, keep everything else unchanged].
```

For transformative or reference-guided editing:

```text
Inputs:
- Image 1: [content, identity, or geometry anchor].
- Image 2: [optional style, material, or other reference].

Goal: Transform [source content] into [new scene, medium, or rendering].
Allowed to change: [scene, pose, materials, palette, lighting, or other editable properties].
Preserve: [selected identity, geometry, composition, proportions, or style invariants].
Reference mapping: Apply only [specific traits] from Image 2 to [specific content] from Image 1.
Integration: [perspective, scale, contact, light, shadows, and visual coherence].
Constraints: [elements that must not transfer, additions to avoid, text or branding rules].
```

Omit irrelevant fields. Specificity should remove ambiguity, not make the prompt longer for its own sake.

## Choose fidelity deliberately

- Start with low quality for drafts, high-volume variants, or latency-sensitive work and evaluate whether it meets the requirement.
- Compare medium or high for dense or small text, detailed diagrams, close portraits, identity-sensitive edits, and high-resolution deliverables.
- Treat quality as an empirical choice: examples that work at medium do not prove that medium is sufficient for every similar task.
- Verify current model documentation before writing API parameters or size constraints. Do not copy parameters from an example when the model's capability table contradicts them.

## Route prompt-authoring tasks

| User intent | Read |
| --- | --- |
| Improve, optimize, clean up, or rewrite an existing image prompt | [rewrite-improve-prompts.md](references/rewrite-improve-prompts.md) |
| Turn a request, idea, or prose description into a new image prompt | [create-prompts-from-requests.md](references/create-prompts-from-requests.md) |

For prompt-authoring work, preserve the user's requested canvas, output count, content inventory, and workflow. Do not solve a difficult prompt by silently reducing or changing the request.

## Route generation tasks

| User intent | Read |
| --- | --- |
| Explain structured information visually | [infographics.md](references/infographics.md) |
| Create a candid, real-camera-looking image | [natural-photorealism.md](references/natural-photorealism.md) |
| Reconstruct a historically or culturally grounded scene | [world-knowledge-scenes.md](references/world-knowledge-scenes.md) |
| Explore an original scalable brand mark | [logos.md](references/logos.md) |
| Create a new campaign or advertisement from a brief | [ads.md](references/ads.md) |
| Turn a narrative into sequential panels | [comic-strips.md](references/comic-strips.md) |
| Render a credible shipped interface | [ui-mockups.md](references/ui-mockups.md) |
| Teach a scientific or classroom concept | [scientific-educational-visuals.md](references/scientific-educational-visuals.md) |
| Build a slide, workflow, chart, or business artifact | [slides-diagrams-charts.md](references/slides-diagrams-charts.md) |
| Visualize a tactile seasonal card | [holiday-card-mockups.md](references/holiday-card-mockups.md) |
| Design an original packaged collectible or merch concept | [collectible-merch-concepts.md](references/collectible-merch-concepts.md) |

## Route editing tasks

| User intent | Read |
| --- | --- |
| Localize text in existing artwork without redesigning it | [translate-image-text.md](references/translate-image-text.md) |
| Preserve a reference's visual language while changing content | [style-transfer.md](references/style-transfer.md) |
| Fit supplied garments while preserving the person | [virtual-try-on.md](references/virtual-try-on.md) |
| Turn a sketch into a realistic render | [sketch-to-render.md](references/sketch-to-render.md) |
| Isolate and lightly polish an existing catalog product | [product-mockups.md](references/product-mockups.md) |
| Place a product or reference into marketing art with exact copy | [text-in-image-marketing.md](references/text-in-image-marketing.md) |
| Change only weather, season, or time of day | [lighting-weather-edits.md](references/lighting-weather-edits.md) |
| Remove one object surgically | [object-removal.md](references/object-removal.md) |
| Recontextualize one referenced person in a new scene | [person-scene-compositing.md](references/person-scene-compositing.md) |
| Combine elements from two or more indexed images | [multi-image-compositing.md](references/multi-image-compositing.md) |
| Replace one item in an interior without redesigning the room | [interior-object-swap.md](references/interior-object-swap.md) |

## Route iterative workflows

| User intent | Read |
| --- | --- |
| Keep one illustrated character consistent across scenes or pages | [character-consistent-storybook.md](references/character-consistent-storybook.md) |

For hybrids, combine only the directly relevant guidance. For example, pair ads with text-in-image marketing when supplied product imagery must be preserved, or pair character consistency with comic strips for recurring characters across panels.

## Check the prompt before use

- Confirm the operation matches the available inputs: translation and source-preserving transformations are edits, even if the desired result is a new asset.
- Resolve contradictions between requested changes and preserve constraints.
- Confirm every supplied image has an index and role.
- Confirm all required text and data are literal, complete, and constrained against extras.
- Confirm people have explicit framing, gaze, pose, scale, and interactions when relevant.
- Confirm a preservation edit identifies one clear delta and an adequate preserve list. Confirm a transformative edit distinguishes allowed changes from selected invariants.
- Treat model world knowledge as a starting point, not proof. Explicitly provide and independently verify non-negotiable historical, scientific, or factual details when accuracy matters.
- Avoid promising pixel-perfect text, identity, or geometry. Use strong constraints, inspect the result, and iterate.
