# 🧠 Agent Skills

A collection of reusable skills for AI coding agents (Amp, Claude Code, and compatible MCP clients).

## Installation

Install any skill with a single command:

```bash
npx @anthropic-ai/agent-skills install <skill-name>
```

Or manually copy the skill directory into your project:

```bash
# Project-level
cp -r skills/<skill-name> .agents/skills/<skill-name>

# Global (all projects)
cp -r skills/<skill-name> ~/.agents/skills/<skill-name>
```

## Available Skills

| Skill | Description | MCP | Auth |
|-------|-------------|-----|------|
| [deepwiki](./skills/deepwiki) | AI-powered docs & Q&A for any public GitHub repo | ✅ Remote | None (free) |

## Skill Structure

Each skill follows the standard agent skill format:

```
skills/<skill-name>/
├── SKILL.md      # Frontmatter + instructions (required)
└── mcp.json      # Bundled MCP server config (optional)
```

## Contributing

1. Fork this repo
2. Create your skill under `skills/<skill-name>/`
3. Ensure `SKILL.md` has valid frontmatter (`name`, `description`)
4. Submit a PR

### Frontmatter Requirements

```yaml
---
name: my-skill        # lowercase, hyphens only, matches directory name
description: "Does X when Y. Use for Z tasks."
---
```

## License

MIT
