# Product Extraction and Clean Mockups

Use this reference to isolate and lightly polish an existing photographed product for catalogs, marketplaces, or design systems. Preserve product geometry and label integrity.

## Prompt pattern

```text
Image 1 contains the product to extract.
Place that product centered on a plain [white/color] opaque background with [scale and padding].

Edges: crisp continuous silhouette, clean fine details, no halos, color fringing, leftover background, or clipped edges.
Preserve exactly: product geometry, proportions, materials, colors, package artwork, label wording, typography, and label placement.
Allowed changes only: remove the original background, apply very light photographic cleanup, and add a subtle realistic contact shadow [if wanted].
Do not restyle, reshape, relabel, retouch heavily, invent text, add props, add logos, or add a watermark. Keep the product unchanged.
```

For `gpt-image-2`, request an opaque background and use a downstream background-removal step if the final asset must be transparent. Inspect small label text and the full edge contour after generation.
