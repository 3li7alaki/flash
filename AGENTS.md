# flash

## Key conventions

- All commands must work headlessly via flags — Claude Code and CI can't use interactive prompts
- AI features are optional — core review works offline. Check `config.ai.enabled` before calling agents
- Default AI model is DeepSeek V3 (cheap). Don't suggest expensive models
- When generating cards from codebase content, write `.fc` files directly — don't call `flash gen` (wastes API tokens)

## Specs and docs

- **PRODUCT.md** — `.fc` format spec, parsing rules, agent architecture, config schema

## Version bumping

Use `scripts/bump.sh [major|minor|patch]` — updates package.json + plugin.json + marketplace.json.
