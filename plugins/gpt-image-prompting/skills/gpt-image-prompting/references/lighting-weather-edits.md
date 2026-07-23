# Lighting, Season, and Weather Edits

Use this reference to restage an existing image by time of day, season, weather, or atmosphere while preserving the scene itself.

## Prompt pattern

```text
Image 1 is the base scene.
Change only the environmental conditions to [specific time/season/weather].

Update coherently:
- sky and ambient light: [description]
- light direction, softness, and color: [description]
- shadows and reflections: [description]
- atmosphere or precipitation: [description]
- physically affected surfaces: [wetness, snow accumulation, frost, haze, etc.]

Preserve exactly: every person's identity and pose, object geometry and placement, architecture, camera angle, crop, perspective, composition, labels, logos, and unrelated colors.
Do not move, add, remove, or redesign objects. Keep everything else unchanged.
```

Describe the physical consequences of the new condition, not just its name. Repeat the scene-invariant list on every follow-up to limit drift.
