# Style Transfer

Use this reference when an image supplies visual language—palette, texture, brushwork, line quality, grain, or rendering treatment—but not semantic content to copy. Use either a text-defined new subject or a separate base content image.

## Variant 1: Style reference plus new subject

```text
Image 1 is the style reference.
Use only its visual language: [palette], [texture/brushwork], [line or shape treatment], [lighting/grain], and [level of detail].

Create [new subject and action] in [new scene/background].
Composition: [framing, viewpoint, placement].
Preserve from Image 1: [specific style cues].
Do not preserve: [source subjects, text, logos, layout, or objects that should not carry over].
Constraints: [background and framing requirements]; no extra elements, text, watermark, or unintended source content.
```

Describe the retained style traits rather than saying only `same style`. Make a clear separation between visual treatment and semantic content so the source subject does not leak into the result.

## Variant 2: Base content plus style reference

```text
Inputs:
- Image 1: base content image. Preserve its [subjects/identity/layout/geometry/composition].
- Image 2: style reference only.

Restyle the content of Image 1 using only these visual traits from Image 2: [palette], [texture/brushwork], [line or shape treatment], [lighting/grain], and [level of detail].
Allowed to change: rendering medium, surface treatment, palette, and other explicitly named style properties.
Preserve from Image 1: [subject identity, pose, object count, silhouettes, spatial arrangement, crop, viewpoint, and text as applicable].
Do not transfer from Image 2: its subjects, objects, composition, text, logos, or background.
Constraints: [any fixed background/framing]; no hybrid subjects, extra elements, unintended redesign, or watermark.
```

When the new style necessarily changes color or texture, do not also claim those properties must remain unchanged. Resolve conflicts between the transferred style and the base-image preserve list before generating.
