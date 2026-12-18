# Frontitude for AI agents

[Frontitude](https://www.frontitude.com) is where product teams manage their UX content, from design to development, in every language. It keeps a team's copy in one place: the copy in their Figma designs, a library of reusable copy that their code uses, its translations and review status, and the style guide the copy should follow.

Teams work in Frontitude through its web app and its Figma plugin, and developers sync copy with their code through the Frontitude CLI. This plugin connects your AI agent to the same workspace. The MCP server lets the agent read and change your copy. The skills teach it how to do Frontitude work well.

## MCP server

Frontitude runs a remote MCP server. There is nothing to install.

- Endpoint: `https://mcp.frontitude.com/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth 2.1 in your browser. There is no API key to create.

The server lets an agent read and change the copy in your Frontitude workspace: texts in your projects, the copy library, tags, variables and languages, and, where your workspace has them turned on, style guides, audits and findings. A connection works in one workspace and reaches only what its user can open in Frontitude. [What your agent can do](#what-your-agent-can-do) lists the jobs.

### Connect

**Claude Code**

```bash
claude mcp add --transport http frontitude https://mcp.frontitude.com/mcp
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "frontitude": { "type": "http", "url": "https://mcp.frontitude.com/mcp" }
  }
}
```

**Cursor** (`mcp.json`, or Settings > Cursor Settings > MCP)

```json
{
  "mcpServers": {
    "frontitude": { "url": "https://mcp.frontitude.com/mcp" }
  }
}
```

**Claude (claude.ai and Claude Desktop):** open [Frontitude in Claude's directory](https://claude.ai/directory/14da2446-5b2c-4b4c-a388-d15a7645ee41) and select Connect. If your company has to approve it first, Claude shows Request instead. Then sign in when Claude sends you to Frontitude. If your organization does not allow directory connectors, add a custom connector instead: Customize > Connectors > Add custom connector, then paste `https://mcp.frontitude.com/mcp` and sign in with Frontitude.

**Codex**

```bash
codex mcp add frontitude --url https://mcp.frontitude.com/mcp
codex mcp login frontitude
```

Or add it to `~/.codex/config.toml`, then run `codex mcp login frontitude`:

```toml
[mcp_servers.frontitude]
url = "https://mcp.frontitude.com/mcp"
```

**ChatGPT:** open the [Frontitude plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b1520d3513c8191ba55f451c13dc3e7) (or Plugins in the sidebar), select Install plugin, select Connect if ChatGPT asks, and sign in with Frontitude. The plugin brings the MCP server and the skills. A workspace admin can block a plugin or its app, and ChatGPT then shows "Disabled by admin".

Other agents that take a remote MCP server by URL use the same endpoint. You need a Frontitude account. The plugin below adds the skills on top of this server.

## What your agent can do

- Write and change UI copy that follows your style guide, and reuse the copy your library already has.
- Audit copy against your style guide, in a code change, a whole repo or your Frontitude projects, and fix or dismiss the findings with you.
- Give copy accurate design context, so the right rules apply to it.
- Find duplicate and unused copy in your library, and merge or clean it up.
- Review proposed style guide changes, fix a rule that flags good copy, and add rules and terms.
- Connect your repo with the Frontitude CLI, so copy moves between Frontitude and your strings files.

Every change your agent makes in Frontitude is attributed to you.

## Skills

| Skill                             | Use it to                                                                         |
| --------------------------------- | --------------------------------------------------------------------------------- |
| `frontitude`                      | Learn how Frontitude works, and pick the skill for a task                         |
| `frontitude-write-copy`           | Write or change UI copy that follows your style guide                             |
| `frontitude-audit`                | Audit copy in code or in Frontitude, and work through the findings                |
| `frontitude-design-context`       | Say what each string is and where it shows, so the right rules apply              |
| `frontitude-maintain-library`     | Find duplicate and unused copy components, and keep the library tidy              |
| `frontitude-maintain-style-guide` | Review proposals, fix rules that judge copy wrongly, and add rules and terms      |
| `frontitude-setup`                | Connect your agent, set up the CLI, bring a product in, and add checks to your CI |

You do not need to name a skill. Ask in your own words, such as "check the copy in my change", and the agent picks the skill.

## Install

Install the plugin, which brings the MCP server and all the skills. If your agent takes skills only, install all of them and connect the MCP server: the skills work together.

| Agent                  | How                                                                                                                                               |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Claude Code            | `/plugin marketplace add frontitude/skills`, then `/plugin install frontitude@frontitude`                                                         |
| Gemini CLI             | `gemini extensions install https://github.com/frontitude/skills`                                                                                  |
| Antigravity CLI        | `agy plugin install https://github.com/frontitude/skills`                                                                                         |
| VS Code (Copilot)      | Command Palette: **Chat: Install Plugin from Source**, then paste `https://github.com/frontitude/skills`                                          |
| Any agent, skills only | `npx skills add frontitude/skills`, then [connect the MCP server](https://developer.frontitude.com/mcp/connecting)                                |
| Cursor                 | The Cursor plugin manifest is in this repo, for the Cursor Marketplace. It is not listed there yet, so [connect the MCP server](#connect) by hand |
| Kiro                   | [Connect the MCP server](#connect) by hand                                                                                                        |
| Codex                  | `codex plugin marketplace add frontitude/skills`, then `codex plugin add frontitude@frontitude`, or install it from `/plugins`                    |
| Claude                 | Claude Code: the row above. claude.ai and Claude Desktop: [connect from the official listing](#connect). Not in the Claude plugin directory yet.  |
| ChatGPT                | Install the [Frontitude plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b1520d3513c8191ba55f451c13dc3e7) from the ChatGPT plugin directory   |

You need a Frontitude account. The style guide and audit tools appear only where your workspace has them turned on.

## Data

- The plugin files are text and JSON. They run no code of their own and store nothing.
- The MCP server reads and changes the copy in your Frontitude workspace: texts in your projects, the copy library, tags, variables and languages, and, where your workspace has them turned on, style guides, audits and findings.
- A connection works in one workspace. It reaches only what you can open and edit in Frontitude.
- Changes your agent makes show under your name in Frontitude, like the changes you make yourself.
- You sign in with OAuth in your browser. There is no API key.
- The MCP server holds nothing between requests.
- An editor or an admin can switch AI tools on or off for the whole workspace.
- Some skills (`frontitude-setup`, `frontitude-audit` and `frontitude-write-copy`) may have your agent run the Frontitude CLI, `@frontitude/cli`. You install the CLI yourself. It talks to `https://app.frontitude.com`, which is Frontitude's own service. It sends the entries of your strings files: key, text, language and file path. An audit can also send the git commit id.
- Some MCP tools start Frontitude's own AI features: audits, style guide improvements, auto-translation and component search. These send the content they work on to Frontitude's AI providers: Anthropic, Microsoft Azure OpenAI and Cohere. The privacy policy says these providers may not use your content to train their models.

Read the [privacy policy](https://www.frontitude.com/privacy-policy) and the [security page](https://security.frontitude.com) for how Frontitude handles your data.

## Sign in

The first time your agent uses Frontitude, it opens a browser for you to sign in. If it does not, sign in from the agent's MCP screen: `/mcp` in Claude Code, `/mcp auth frontitude` in Gemini CLI.

## Update

Frontitude tells your agent which version of the skills is current, and your agent tells you once when yours is older.

| Installed with  | Update with                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------- |
| Claude Code     | `/plugin marketplace update frontitude`, or turn on auto-update in `/plugin` > Marketplaces |
| Gemini CLI      | `gemini extensions update frontitude`                                                       |
| Antigravity CLI | `agy plugin install https://github.com/frontitude/skills` again                             |
| Codex           | `codex plugin marketplace upgrade frontitude`                                               |
| VS Code         | Command Palette: **Chat: Update Plugins**                                                   |
| `npx skills`    | `npx skills update`                                                                         |

## Docs

The developer docs, with the MCP server and the CLI: https://developer.frontitude.com/
