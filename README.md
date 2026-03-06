# 🧠 Agent Skills

A collection of reusable skills for AI coding agents.

Supports **Amp**, **Claude Code**, **Cursor**, **Codex**, **Gemini CLI**, **GitHub Copilot**, **Windsurf**, and [37 more agents](https://www.npmjs.com/package/skills#supported-agents).

## Installation

### Via `npx skills` (Recommended)

```bash
# Install all skills
npx skills add agents-skills/agents-skills

# Install only the deepwiki skill
npx skills add agents-skills/agents-skills --skill deepwiki

# Install globally (available across all projects)
npx skills add agents-skills/agents-skills --skill deepwiki -g

# Install to specific agents
npx skills add agents-skills/agents-skills --skill deepwiki -a amp -a claude-code

# List available skills first
npx skills add agents-skills/agents-skills --list
```

### Manual Install

```bash
# Global (all projects)
cp -r skills/deepwiki ~/.agents/skills/deepwiki

# Project-level
cp -r skills/deepwiki .agents/skills/deepwiki
```

## Available Skills

| Skill | Description | MCP | Auth |
|-------|-------------|-----|------|
| [deepwiki](./skills/deepwiki) | AI-powered docs & Q&A for any public GitHub repo via [DeepWiki MCP](https://mcp.deepwiki.com) | ✅ Remote HTTP | None (free) |

## Skill Structure

Each skill follows the [Agent Skills specification](https://agentskills.io/):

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

### Create a new skill template

```bash
npx skills init my-skill
```

## Related

- [Agent Skills Specification](https://agentskills.io/)
- [Skills Directory](https://skills.sh/)
- [`skills` CLI on npm](https://www.npmjs.com/package/skills)
- [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills)

## License

MIT
