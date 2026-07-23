# Virtual Clothing Try-On

Use this reference to place supplied garments on a person while preserving identity, pose, body geometry, and the original scene.

## Map the inputs

- Assign Image 1 as the person/base image.
- Assign each remaining image one garment role; do not pass duplicate or ambiguous inputs.
- State layering order and which visible garment areas should replace the original outfit.

## Prompt pattern

```text
Inputs:
- Image 1: person and base scene.
- Image 2: [garment and layer/position].
- Image 3: [garment and layer/position].

Dress the person in Image 1 using only the supplied garments. Change only the clothing.
Preserve exactly: facial identity and features, skin tone, body shape, proportions, pose, gaze, expression, hair, hands, and all exposed body regions.
Fit: follow the existing body geometry and pose with realistic sizing, drape, folds, seams, tension, overlap, and occlusion.
Integration: match the original lighting, shadows, color temperature, perspective, and image quality so the clothing looks naturally worn.
Preserve the background, crop, camera angle, framing, and surrounding objects.
Do not add accessories, alter the person, redesign the garments, expose unrelated logos, add text, or add a watermark. Keep everything else unchanged.
```

Inspect identity, hands, garment boundaries, layering, and contact shadows. Repeat the full preserve list on every correction.
