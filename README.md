# opencode Swarm Template

Boilerplate to quickly scaffold a new project with opencode swarm + Jira integration.

## What you get

- `.opencode/opencode.json` — Jira MCP server config (fill in your domain & email)
- `.opencode/AGENTS.md` — Jira workflow template for swarm planning
- `.gitignore` — sane defaults

## Prerequisites

- [opencode](https://opencode.ai) CLI installed
- `opencode-swarm` and `opencode-gemini-auth@latest` plugins installed globally (see `~/.config/opencode/opencode.json`)
- `JIRA_API_TOKEN` env var set (generate at https://id.atlassian.com/manage-profile/security/api-tokens)

## Usage

```bash
# 1. Start a new project
mkdir my-new-project && cd my-new-project
git init

# 2. Copy this template
cp -r ../opencode-template/.opencode .
cp ../opencode-template/.gitignore .

# 3. Customize Jira settings
#    Edit .opencode/opencode.json → set JIRA_HOST and JIRA_EMAIL
#    Edit .opencode/AGENTS.md → set project key and story mapping

# 4. Open in opencode
opencode
```
