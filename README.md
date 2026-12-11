<p align="center">
  <a href="https://getunblocked.com/?utm_source=github&utm_medium=readme&utm_campaign=skills">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://getunblocked.com/public/unblocked-logo-wordmark-on-dark.svg">
      <img src="https://getunblocked.com/public/unblocked-logo-wordmark.svg" alt="Unblocked" height="48">
    </picture>
    <h3 align="center">Unblocked MCP and agent skills</h3>
  </a>
</p>

<p align="center">
  Agent Skills from Unblocked
</p>

<p align="center">
  <a href="https://docs.getunblocked.com/?utm_source=github&utm_medium=readme&utm_campaign=skills"><strong>Docs</strong></a> ·
  <a href="https://docs.getunblocked.com/api-reference?utm_source=github&utm_medium=readme&utm_campaign=skills"><strong>API</strong></a> ·
  <a href="https://docs.getunblocked.com/changelog?utm_source=github&utm_medium=readme&utm_campaign=skills"><strong>Changelog</strong></a> ·
  <a href="https://getunblocked.com/?utm_source=github&utm_medium=readme&utm_campaign=skills"><strong>Unblocked</strong></a>
</p>

---

[Unblocked](https://getunblocked.com/?utm_source=github&utm_medium=readme&utm_campaign=skills) gives coding agents organizational context from code, pull requests, docs, issues, and conversations. Unblocked MCP makes that context available through the Model Context Protocol. Agent skills teach agents when and how to use it.

This repository contains public connection documentation, [MCP Registry metadata](server.json), and agent skills. It does not contain the hosted server's implementation. The skills follow the open [Agent Skills specification](https://agentskills.io/specification).

## Connect to hosted Unblocked MCP

You need an Unblocked account with access to your team's workspace. To set up Unblocked, first [connect your source code](https://docs.getunblocked.com/connecting-source-code?utm_source=github&utm_medium=readme&utm_campaign=skills). Then [add data sources](https://docs.getunblocked.com/configuring-data-sources?utm_source=github&utm_medium=readme&utm_campaign=skills) such as documentation, issue trackers, and messaging platforms to give your agents context beyond the code. Follow the [MCP setup guide](https://docs.getunblocked.com/unblocked-mcp/mcp-overview?utm_source=github&utm_medium=readme&utm_campaign=skills) to connect your coding agent.

1. Add a remote MCP server in a client that supports Streamable HTTP and OAuth.
2. Set the server URL to `https://getunblocked.com/api/mcpsse`.
3. Select Streamable HTTP, sometimes shown as HTTP in the client.
4. Follow the client's OAuth prompt. Sign in to Unblocked and authorize the connection.

See the [current remote connection instructions](https://docs.getunblocked.com/unblocked-mcp/install-other?utm_source=github&utm_medium=readme&utm_campaign=skills#remote-mcp) for client setup and authentication details.

## MCP tools

The hosted MCP server exposes three tools:

| MCP tool | Purpose |
|----------|---------|
| [`context_research`](https://docs.getunblocked.com/unblocked-mcp/mcp-context-research?utm_source=github&utm_medium=readme&utm_campaign=skills) | Research across code, pull requests, docs, issues, and conversations. Returns an answer with source citations. |
| [`context_get_urls`](https://docs.getunblocked.com/unblocked-mcp/mcp-context-get-urls?utm_source=github&utm_medium=readme&utm_campaign=skills) | Retrieve content from one or more known URLs. |
| `context_get_rules` | Retrieve a repository's coding rules and conventions. |

MCP tools, CLI commands, and skills are separate. The [Unblocked CLI](https://docs.getunblocked.com/unblocked-cli/cli-overview?utm_source=github&utm_medium=readme&utm_campaign=skills) provides commands such as `unblocked context-research` and `unblocked context-get-urls`. It also provides `context-search-*` and `context-query-*` commands. Those extra commands are not hosted MCP tools. The skills below guide agents through these workflows.

## Available skills

| Skill | Description |
|-------|-------------|
| [unblocked-context-research](skills/unblocked-context-research/) | Research across connected sources using MCP or the CLI |
| [unblocked-context-search-code](skills/unblocked-context-search-code/) | Search code across connected repositories using the CLI |
| [unblocked-context-search-prs](skills/unblocked-context-search-prs/) | Search pull request descriptions and reviews using the CLI |
| [unblocked-context-search-issues](skills/unblocked-context-search-issues/) | Search issue trackers using the CLI |
| [unblocked-context-search-documentation](skills/unblocked-context-search-documentation/) | Search documentation using the CLI |
| [unblocked-context-search-messages](skills/unblocked-context-search-messages/) | Search team conversations using the CLI |
| [unblocked-context-query-issues](skills/unblocked-context-query-issues/) | Retrieve issues filtered by project and person using the CLI |
| [unblocked-context-query-prs](skills/unblocked-context-query-prs/) | Retrieve pull requests filtered by repository and person using the CLI |
| [unblocked-context-get-urls](skills/unblocked-context-get-urls/) | Retrieve URL content using MCP or the CLI |
| [unblocked-tools-guide](skills/unblocked-tools-guide/) | Choose between CLI commands and MCP tools, run headless, and handle unavailable tools |

## Setup

### Unblocked CLI installer

On macOS and Linux, this command installs the Unblocked CLI, configures supported coding agents, installs skills, and starts OAuth authentication:

```bash
curl -fsSL https://getunblocked.com/install-mcp.sh | bash
```

See the [MCP setup guide](https://docs.getunblocked.com/unblocked-mcp/mcp-overview?utm_source=github&utm_medium=readme&utm_campaign=skills) for supported clients and platform instructions.

### Claude plugin

Connect this repository as a plugin directly in Claude Code:

```bash
claude plugin marketplace add unblocked/skills
claude plugin install unblocked-skills
```

### Devin plugin

Install the plugin for your personal Devin scope:

```bash
devin plugins install unblocked/skills
```

To install it for an organization or enterprise, open Customize, select Add plugin, choose From repository, and enter `unblocked/skills`.

### Cursor plugin

This repository is a single Cursor plugin. It installs all skills and configures the hosted Unblocked MCP server.

To test it as a local plugin:

```bash
mkdir -p ~/.cursor/plugins/local
git clone https://github.com/unblocked/skills ~/.cursor/plugins/local/unblocked-skills
```

Restart Cursor or run `Developer: Reload Window`. Open Customize and confirm that the Unblocked skills and MCP server are present. Cursor will start the Unblocked OAuth flow when the MCP server needs authentication.

### Using the Skills CLI

```bash
bunx skills add unblocked/skills
```

### Manual copy

Copy the skill directory into your agent's skills folder. Replace `<skill-name>` with a directory such as `unblocked-context-research` or `unblocked-context-get-urls`:

```bash
# Claude Code
cp -r skills/<skill-name> ~/.claude/skills/

# Cursor
cp -r skills/<skill-name> .cursor/skills/
```

## Documentation and support

- [Unblocked MCP product overview](https://getunblocked.com/unblocked-mcp/?utm_source=github&utm_medium=readme&utm_campaign=skills)
- [Product documentation](https://docs.getunblocked.com/what-is-unblocked?utm_source=github&utm_medium=readme&utm_campaign=skills)
- [Contact Unblocked support](https://getunblocked.com/dashboard?showIntercom=true)
