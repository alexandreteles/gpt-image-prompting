# GPT Image Prompting

A portable Agent Skill for creating, rewriting, and troubleshooting prompts for OpenAI GPT Image generation and editing models. It follows the prompting fundamentals and use-case patterns in OpenAI's [GPT Image prompting guide](https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide).

This is an independent community project. It is not affiliated with or endorsed by OpenAI or Anthropic.

## What it does

- Turns requests and creative briefs into production-ready image prompts.
- Rewrites supplied prompts without changing the requested canvas, output count, content inventory, or workflow.
- Handles generation, precision edits, identity-preserving edits, and multi-image compositing.
- Routes to focused references for ads, infographics, UI, character consistency, text rendering, photorealism, and other supported use cases.
- Executes image generation only when the user requests an image and the host exposes a compatible image tool; otherwise it returns prompt text.

Example requests:

```text
Improve this GPT Image prompt: ...

Create a 16:9 product-ad prompt from this brief: ...

Write an edit prompt that changes only the jacket and preserves everything else.

Generate this image from my description. Use the skill to construct the prompt first.
```

## Install as a plugin

Replace `OWNER/REPOSITORY` with this repository's GitHub slug after publishing.

### Codex

```bash
codex plugin marketplace add OWNER/REPOSITORY
codex plugin add gpt-image-prompting@image-prompts
```

Invoke the skill as `$gpt-image-prompting`, or describe an image-prompting task naturally.

### Claude Code

```bash
claude plugin marketplace add OWNER/REPOSITORY
claude plugin install gpt-image-prompting@image-prompts
```

The installed plugin skill is available as `/gpt-image-prompting:gpt-image-prompting`. Claude may also select it automatically when the request matches its description.

## Install only the skill

For a user-level Codex installation on POSIX systems:

```bash
mkdir -p ~/.agents/skills
cp -R plugins/gpt-image-prompting/skills/gpt-image-prompting ~/.agents/skills/
```

For a user-level Claude Code installation:

```bash
mkdir -p ~/.claude/skills
cp -R plugins/gpt-image-prompting/skills/gpt-image-prompting ~/.claude/skills/
```

For a project-level installation, copy the skill to `.agents/skills/` for Codex or `.claude/skills/` for Claude Code.

## Use the checkout as a standalone workspace

Clone the repository, change into its root, launch `codex` or `claude`, and ask for an image-prompt task. [`AGENTS.md`](AGENTS.md) routes Codex to the bundled skill, while [`CLAUDE.md`](CLAUDE.md) imports the same instructions for Claude Code. No separate installation is required in this mode.

These repository instructions support standalone use; installed plugins still rely on their manifests and bundled skill discovery.

## How it is organized

```text
.
├── .agents/plugins/marketplace.json
├── .claude-plugin/marketplace.json
├── AGENTS.md
├── CLAUDE.md
└── plugins/gpt-image-prompting/
    ├── .codex-plugin/plugin.json
    ├── .claude-plugin/plugin.json
    └── skills/gpt-image-prompting/
        ├── SKILL.md
        ├── agents/openai.yaml
        └── references/
```

`SKILL.md` contains the shared workflow and routes each request to only the relevant references. `agents/openai.yaml` supplies Codex-specific UI metadata and can be ignored by other Agent Skills clients.

Model, size, quality, and other API controls are execution settings rather than creative prompt text. Verify them against current model documentation because supported values can change.

## Attribution

The skill is based on prompting guidance and examples from OpenAI's [GPT Image prompting guide](https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide) and the [OpenAI Cookbook](https://github.com/openai/openai-cookbook). See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## License

Original project material is released under the [WTFPL](LICENSE). Material adapted from the OpenAI Cookbook remains subject to its MIT license as described in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
