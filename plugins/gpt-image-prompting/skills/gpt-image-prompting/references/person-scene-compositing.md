# Insert a Person into a Scene

Use this reference to recontextualize a person from one identity image in a newly generated scene. Lock identity separately from traits the new scene is allowed to change.

## Prompt pattern

```text
Image 1 is the identity reference for the person.
Create a photorealistic scene in which this same person is [action] in [setting].

Preserve identity: [facial features, skin tone, distinctive traits, hair when unchanged].
Allowed changes: [pose, gaze, expression, outfit, dirt/wetness, or other scene-driven changes].
Body and action: [full/partial body framing, scale, limb position, hand/object interaction, gaze direction].
Environment: [location, time, weather, foreground/background action].
Integration: believable scale, perspective, contact, occlusion, light, shadows, color temperature, and depth of field.
Visual treatment: grounded real-camera photography with [specific cues].
Constraints: no identity drift, duplicate person, anatomical distortion, pasted-on edges, unrelated text, watermark, movie-poster grading, or stylized composition [when natural realism is wanted].
```

Do not say merely `put this person there`. Specify action geometry, gaze, framing, and which appearance changes are permitted.
