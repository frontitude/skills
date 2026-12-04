# Frontitude for AI agents

[Frontitude](https://www.frontitude.com) is where product teams manage their UX content, from design to development, in every language. It keeps a team's copy in one place: the copy in their Figma designs, a library of reusable copy that their code uses, its translations and review status, and the style guide the copy should follow.

Teams work in Frontitude through its web app and its Figma plugin, and developers sync copy with their code through the Frontitude CLI. This plugin connects your AI agent to the same workspace. The MCP server lets the agent read and change your copy. The skills teach it how to do Frontitude work well.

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

| Agent                          | How                                                                                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Claude Code                    | `/plugin marketplace add frontitude/skills`, then `/plugin install frontitude@frontitude`                                 |
| Gemini CLI                     | `gemini extensions install https://github.com/frontitude/skills`                                                          |
| Antigravity CLI                | `agy plugin install https://github.com/frontitude/skills`                                                                 |
| VS Code (Copilot)              | Command Palette: **Chat: Install Plugin from Source**, then paste `https://github.com/frontitude/skills`                  |
| Any agent, skills only         | `npx skills add frontitude/skills`, then [connect the MCP server](https://developer.frontitude.com/mcp/connecting)        |
| Claude, Cursor, Codex, ChatGPT | Coming to their plugin directories. Until then, [connect the MCP server](https://developer.frontitude.com/mcp/connecting) |

You need a Frontitude account. The style guide and audit tools appear only where your workspace has them turned on.

## Sign in

The first time your agent uses Frontitude, it opens a browser for you to sign in. If it does not, sign in from the agent's MCP screen: `/mcp` in Claude Code, `/mcp auth frontitude` in Gemini CLI.

## Update

Frontitude tells your agent which version of the skills is current, and your agent tells you once when yours is older.

| Installed with  | Update with                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------- |
| Claude Code     | `/plugin marketplace update frontitude`, or turn on auto-update in `/plugin` > Marketplaces |
| Gemini CLI      | `gemini extensions update frontitude`                                                       |
| Antigravity CLI | `agy plugin install https://github.com/frontitude/skills` again                             |
| VS Code         | Command Palette: **Chat: Update Plugins**                                                   |
| `npx skills`    | `npx skills update`                                                                         |

## Docs

The developer docs, with the MCP server and the CLI: https://developer.frontitude.com/
