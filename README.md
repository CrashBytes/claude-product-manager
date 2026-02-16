# Product Manager — Claude Code Plugin

A Claude Code plugin that teaches Claude to act as an experienced Product Manager. Drafts PRDs, builds roadmaps, conducts market analysis, defines OKRs, and plans go-to-market strategy.

## Commands

| Command | Description |
|---|---|
| `/prd` | Draft a product requirements document with goals, personas, requirements, and timeline |
| `/roadmap` | Build a product roadmap with themes, milestones, and Now/Next/Later time horizons |

## Skill Capabilities

- Product requirements documents (PRDs)
- Roadmapping (Now/Next/Later, quarterly, annual)
- Market analysis (TAM/SAM/SOM)
- OKRs and success metrics (AARRR framework)
- Competitive analysis and positioning
- Go-to-market strategy
- Product-market fit assessment

## Installation

```bash
/plugin install product-manager@claude-plugin-directory
```

Or install directly:

```bash
/plugin install-from https://github.com/CrashBytes/claude-product-manager
```

## MCP Integrations

Connect project management tools for product data:

| Platform | Setup |
|---|---|
| Jira / Confluence | `claude mcp add atlassian-mcp-server --transport streamable-http --url https://mcp.atlassian.com/v1/sse` |
| GitHub Projects | `claude mcp add github -- npx -y @modelcontextprotocol/server-github` |
| Linear | `claude mcp add linear -- npx -y @ibraheem4/linear-mcp` |

## Part of the CrashBytes Role Skills Collection

- [claude-scrum-master](https://github.com/CrashBytes/claude-scrum-master)
- [claude-product-owner](https://github.com/CrashBytes/claude-product-owner)
- [claude-product-manager](https://github.com/CrashBytes/claude-product-manager)
- [claude-ux-ui-developer](https://github.com/CrashBytes/claude-ux-ui-developer)
- [claude-infosec-engineer](https://github.com/CrashBytes/claude-infosec-engineer)
- [claude-devops-engineer](https://github.com/CrashBytes/claude-devops-engineer)
- [claude-migration-engineer](https://github.com/CrashBytes/claude-migration-engineer)

## License

Apache 2.0
