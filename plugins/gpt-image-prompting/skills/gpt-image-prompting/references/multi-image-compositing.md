# Multi-Image Referencing and Compositing

Use this reference to combine elements from two or more inputs while preserving a chosen base scene.

## Map every input

- Name each image by index, description, and role: base, donor, style, identity, garment, or layout reference.
- Identify the exact donor element and its destination relative to a stable object in the base.
- State which elements must not transfer.

## Prompt pattern

```text
Inputs:
- Image 1: base scene; preserve its crop, composition, background, and unrelated subjects.
- Image 2: donor for [specific element only].
- Image 3: [optional role].

Transfer only [element] from Image [N] into Image 1 at [precise location and spatial relationship].
Preserve the donor element's [identity/shape/material] while adapting its pose or orientation only as needed for placement.
Match Image 1's scale, perspective, camera height, focus, color temperature, lighting direction, occlusion, contact, reflections, and shadows.
Do not transfer [donor background or unwanted elements], blend identities, move existing objects, recrop the scene, or alter anything else.
```

Inspect scale, contact points, cast shadows, occlusion, edge quality, and accidental leakage from donor backgrounds.
