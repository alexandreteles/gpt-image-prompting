# Repository instructions

## Purpose

This repository packages the `gpt-image-prompting` skill. When this checkout is used directly, treat it as a standalone workspace for producing or executing high-quality GPT Image prompts.

## When to use the skill

Use `plugins/gpt-image-prompting/skills/gpt-image-prompting/SKILL.md` whenever the user asks to create, rewrite, improve, audit, or troubleshoot an image prompt, or asks for image generation, editing, or compositing that benefits from constructing such a prompt.

Do not invoke the skill solely for repository maintenance, packaging, documentation, or unrelated tasks.

## Workflow

1. Read `plugins/gpt-image-prompting/skills/gpt-image-prompting/SKILL.md` completely before acting.
2. Follow its routing tables and read only the prompt-authoring and use-case references that match the request.
3. Preserve the user's requested canvas, aspect ratio, output count, content inventory, and workflow. Never reduce, split, omit, or defer requested content unless the user asks.
4. If the user requests prompt text, return the finished prompt and do not generate an image.
5. If the user requests an image and an image tool is available, construct the prompt, execute it, inspect the result, and refine only as needed.
6. Keep model, quality, size, and API parameters outside the creative prompt. Verify currently supported values before recommending or using them.

## Output behavior

Lead with the usable prompt or completed image result. Keep explanations brief unless the user asks for an audit.

Preserve useful exclusion intent, but express it as positive requirements, invariants, and scoped constraints instead of a detached diffusion-style negative-prompt block. Never promise pixel-perfect text, identity, geometry, or model behavior.

## Skill maintenance

Keep `plugins/gpt-image-prompting/skills/gpt-image-prompting/` as the single canonical skill copy. Keep shared skill metadata and instructions client-neutral, put client-specific packaging outside the skill, and preserve relative reference links when moving files.
