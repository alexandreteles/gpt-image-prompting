# Story-to-Comic Strips

Use this reference to translate a short narrative into a readable sequence. Define one visual beat per panel and make continuity explicit.

## Prompt pattern

```text
Create a [vertical/horizontal/page] comic with [N] [equal-sized/specified] panels in [reading order].
Use a consistent [visual style], setting, character design, palette, and camera logic throughout.

Panel 1 — [setup]: [one concrete visible action and composition].
Panel 2 — [transition]: [one concrete visible action and composition].
Panel 3 — [escalation]: [one concrete visible action and composition].
Panel 4 — [resolution]: [one concrete visible action and composition].

Text: [no dialogue / exact captions or speech in quotes].
Constraints: exactly [N] panels; clear gutters and reading order; no merged scenes, duplicate characters, extra panels, extra text, logos, or watermark.
```

Keep each beat visual and action-focused. For a recurring character whose design must remain stable across separate images or pages, also load the character-consistency reference from the main router.
