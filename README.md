# agent-plugins-marketplace

Personal agent-plugins marketplace. Publishes
[copilot-toolkit](https://github.com/test3207/copilot-toolkit) as an installable
plugin for **VS Code agent plugins** (Copilot harness).

A marketplace is a git repo with a catalog file. This repo's catalog is
[.claude-plugin/marketplace.json](.claude-plugin/marketplace.json); VS Code
reads this format. Plugins live under `plugins/`.

## Plugins

| Plugin | What it provides |
| --- | --- |
| `copilot-toolkit` | `/work`, `/pr-review`, `/dep-audit`, `/tool-dev` and `/onboard-repo` skills, their subagents, helper scripts and templates. Commands carry the plugin prefix, for example `/copilot-toolkit:work`. Requires Node 24 and `git`; `gh` or `az` as the workflow needs. |

## Add this marketplace

VS Code: add `test3207/agent-plugins-marketplace` through **Chat: Open
Customizations** > Browse > Configure Marketplaces, or in `settings.json`:

```jsonc
"chat.plugins.marketplaces": ["test3207/agent-plugins-marketplace"]
```

Then install `copilot-toolkit` from the marketplace. Use one channel per
workspace: with a `.copilot-toolkit` workspace mount also enabled, VS Code 1.148
lists only the plugin copy of the skills, so the mount's local build is ignored.

Workspace-owned configuration stays in your repository: the repo registry at
`.github/prompts/workflows/registry/`, `.github/pr-review.json`, and project
instructions. See the toolkit's
[INSTALL.md](https://github.com/test3207/copilot-toolkit/blob/main/INSTALL.md).

## Layout

```
.claude-plugin/marketplace.json   # catalog
plugins/<plugin>/
  plugin.json                     # Copilot-format manifest
  skills/<name>/SKILL.md          # skills
  agents/<name>.agent.md          # subagents
  scripts/  templates/            # helpers the skills call
  source.json                     # toolkit repository, version and commit
```

## Provenance

`plugins/copilot-toolkit/` is the toolkit's validated build output for a tagged
release, copied by a publish script in the maintainer workspace. Do not edit it
here; change the toolkit and republish. `source.json` names the exact commit.

Claude Code is not a tested target. Only shareable toolkit content is published
here; no infrastructure, inventory or secret material.
