# agent-plugins-marketplace

Personal agent-plugins marketplace. Packages tools from
[copilot-toolkit](https://github.com/test3207/copilot-toolkit) as installable
plugins for **VS Code Agent plugins** and **Claude Code**.

A marketplace is just a git repo with a catalog file. This repo's catalog is
[.claude-plugin/marketplace.json](.claude-plugin/marketplace.json) (Claude
format; VS Code auto-detects it). Individual plugins live under `plugins/`.

## Add this marketplace

VS Code (`settings.json`):

```jsonc
"chat.plugins.marketplaces": ["test3207/agent-plugins-marketplace"]
```

Claude Code:

```shell
/plugin marketplace add test3207/agent-plugins-marketplace
```

Then browse plugins with `@agentPlugins` in the VS Code Extensions view, or
`/plugin install <name>@agent-plugins-marketplace` in Claude Code.

## Layout

```
.claude-plugin/marketplace.json   # catalog (lists plugins)
plugins/<plugin>/
  plugin.json                     # plugin manifest
  skills/<name>/SKILL.md          # bundled skills
  agents/*.agent.md               # bundled agents
  commands/*.md                   # slash commands
```

## Provenance

Plugins here are generated from copilot-toolkit tools by an L2 converter
(design pending). MCP-specific tool wiring (ADO / ICM / Kusto) is stripped
during conversion; each plugin's README notes any MCP servers it expects.

Only shareable toolkit content is published here — no infrastructure,
inventory, or secret material.

