# Translate Text in an Image

Use this reference to localize an existing ad, UI screenshot, package, infographic, or other designed asset. This is an edit: change the text while preserving the design.

## Gather

- Identify the base image, source language, and target language.
- Provide approved target copy when translation must be legally or commercially exact.
- Decide whether minimal reflow is allowed when translated text expands.

## Prompt pattern

```text
Image 1 is the source design.

Translate all visible text from [source language] to [target language].
Use this approved translation where supplied:
- "[source copy]" → "[target copy]"

Change only the text. Render the translation accurately and verbatim with no added, omitted, or duplicated words.
Preserve the original typography style, size, weight, color, alignment, placement, spacing, hierarchy, and line breaks. Reflow only when essential to avoid clipping.
Preserve all logos, icons, imagery, colors, geometry, and layout. Keep everything else unchanged.
```

Check every text region, including small labels. If exact wording is business-critical, supply the translation rather than asking the image model to author it.
