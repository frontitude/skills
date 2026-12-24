# Frontitude for AI agents

[Frontitude](https://www.frontitude.com) is where product teams manage their UX content, from design to development, in every language. It keeps a team's copy in one place: the copy in their Figma designs, a library of reusable copy that their code uses, its translations and review status, and the style guide the copy should follow.

Teams work in Frontitude through its web app and its Figma plugin. This plugin connects your AI agent to the same workspace. The MCP server lets the agent read and change your copy. The skills teach it how to do Frontitude work well.

## MCP server

Frontitude runs a remote MCP server that your agent connects to by URL.

- Endpoint: `https://mcp.frontitude.com/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth 2.1 in your browser. There is no API key to create.

The server lets an agent read and change the copy in your Frontitude workspace: texts in your projects, the copy library, tags, variables and languages, and, where your workspace has them turned on, style guides, audits and findings. A connection works in one workspace and reaches only what its user can open in Frontitude. [What your agent can do](#what-your-agent-can-do) lists the jobs.

### Connect

Each agent has its own short guide in the Frontitude docs. You need a Frontitude account.

- [Connecting overview](https://developer.frontitude.com/mcp/connecting)
- [Claude (claude.ai and Claude Desktop)](https://developer.frontitude.com/mcp/connecting/claude)
- [Claude Code](https://developer.frontitude.com/mcp/connecting/claude-code)
- [Codex](https://developer.frontitude.com/mcp/connecting/codex)
- [Cursor](https://developer.frontitude.com/mcp/connecting/cursor)
- [Gemini CLI](https://developer.frontitude.com/mcp/connecting/gemini-cli)
- [VS Code](https://developer.frontitude.com/mcp/connecting/vs-code)
- [ChatGPT](https://developer.frontitude.com/mcp/connecting/chatgpt)
- [Any other agent that takes a remote MCP server by URL](https://developer.frontitude.com/mcp/connecting/other)

The plugin adds the skills on top of this server.

## What your agent can do

- Write and change UI copy that follows your style guide, and reuse the copy your library already has.
- Audit copy against your style guide, in a code change, a whole repo or your Frontitude projects, and fix or dismiss the findings with you.
- Give copy accurate design context, so the right rules apply to it.
- Find duplicate and unused copy in your library, and merge or clean it up.
- Review proposed style guide changes, fix a rule that flags good copy, and add rules and terms.

Every change your agent makes in Frontitude is attributed to you.

## Skills

| Skill                             | Use it to                                                                    |
| --------------------------------- | ---------------------------------------------------------------------------- |
| `frontitude`                      | Learn how Frontitude works, and pick the skill for a task                    |
| `frontitude-write-copy`           | Write or change UI copy that follows your style guide                        |
| `frontitude-audit`                | Audit copy in code or in Frontitude, and work through the findings           |
| `frontitude-design-context`       | Say what each string is and where it shows, so the right rules apply         |
| `frontitude-maintain-library`     | Find duplicate and unused copy components, and keep the library tidy         |
| `frontitude-maintain-style-guide` | Review proposals, fix rules that judge copy wrongly, and add rules and terms |
| `frontitude-setup`                | Connect your agent to Frontitude                                             |

You do not need to name a skill. Ask in your own words, such as "check the copy in my change", and the agent picks the skill.

## Plugin and skills

The plugin brings the MCP server and all the skills. The guides above show how to add Frontitude to each agent. If your agent takes skills only, use all of them and connect the MCP server: the skills work together.

## Data

- The plugin files are text and JSON. They run no code of their own and store nothing.
- The MCP server reads and changes the copy in your Frontitude workspace: texts in your projects, the copy library, tags, variables and languages, and, where your workspace has them turned on, style guides, audits and findings.
- A connection works in one workspace. It reaches only what you can open and edit in Frontitude.
- Changes your agent makes show under your name in Frontitude, like the changes you make yourself.
- You sign in with OAuth in your browser. There is no API key.
- The MCP server holds nothing between requests.
- An editor or an admin can switch AI tools on or off for the whole workspace.
- The skills fetch no web pages and never run anything on your computer. They use their own text and the MCP tool descriptions.
- Some MCP tools start Frontitude's own AI features: audits, style guide improvements, auto-translation and component search. These send the content they work on to Frontitude's AI providers: Anthropic, Microsoft Azure OpenAI and Cohere. The privacy policy says these providers may not use your content to train their models.

Read the [privacy policy](https://www.frontitude.com/privacy-policy) and the [security page](https://security.frontitude.com) for how Frontitude handles your data.

## Sign in

The first time your agent uses Frontitude, it opens a browser for you to sign in. If it does not, the [connecting guides](https://developer.frontitude.com/mcp/connecting) say where to sign in for your agent.

## Update

Frontitude tells your agent which version of the skills is current, and your agent tells you once when yours is older. The [connecting guides](https://developer.frontitude.com/mcp/connecting) are the place to start for how your agent updates its plugins.

## Docs

The developer docs are at [developer.frontitude.com](https://developer.frontitude.com/).
