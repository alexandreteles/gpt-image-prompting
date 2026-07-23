# Object Removal

Use this reference for a surgical edit that removes one identified item and reconstructs the area it occluded.

## Prompt pattern

```text
Image 1 is the base image.
Remove only [unambiguous target, including color, position, and relation to nearby objects].
Reconstruct the newly revealed area naturally from the surrounding [background/material/pattern], with matching texture, perspective, lighting, and noise.

Preserve exactly: all people and identity details, object positions, background geometry, crop, composition, camera angle, focus, lighting, shadows, color, contrast, text, and logos.
Do not add a replacement object or alter any neighboring element. Keep everything else unchanged.
```

If the target description could match more than one item, identify it spatially before editing. Inspect nearby anatomy, edges, textures, and shadows for collateral changes.
