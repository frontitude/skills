---
name: frontitude-setup
description: Sets up Frontitude for a person and their product. It connects the agent to Frontitude and checks the sign-in and the workspace, sets up the Frontitude CLI in a repo, works out with the user how to bring a product's copy into Frontitude (from Figma designs, from code, or both), and on request adds copy checks to their workflow or CI. Use it when the user wants Frontitude or its CLI set up, connected or checked, wants to start using Frontitude with a product or a codebase, or wants copy checks in their workflow, git hooks, CI or pull requests.
---

# Set up Frontitude

Use this skill to connect an agent to Frontitude and to set up how a team works with it. Do the jobs the user asks for; if they name none, ask what they want. Each job stands on its own. Keep to the common setup, and for anything else point the user to the docs at https://developer.frontitude.com/ or work it out with them.

| Job                                      | What it covers                                                          |
| ---------------------------------------- | ----------------------------------------------------------------------- |
| Connect                                  | The agent reaches Frontitude, and the user is signed in                 |
| [The CLI](cli.md)                        | The Frontitude CLI is installed, signed in and configured for a repo    |
| [Bring a product in](onboard-product.md) | What to settle with the user before a product's copy goes to Frontitude |
| [Workflow](workflow.md) and [CI](ci.md)  | When the team's agents and pipelines write, check and sync copy         |

## Connect

Call `frontitude_ping`. If it answers, tell the user which workspace the connection works in, and ask whether that is the right one.

If there are no Frontitude tools at all, the Frontitude MCP server is not connected. Installing the plugin adds it. With the skills alone, add `https://mcp.frontitude.com/mcp` to the agent as the docs show (https://developer.frontitude.com/mcp/connecting).

If the tools fail because the user is not signed in, ask them to sign in from their agent's MCP settings (`/mcp` in Claude Code, `/mcp auth frontitude` in Gemini CLI); it opens a browser. If some tools are missing, the feature is off in this workspace or not granted to this connection (the style guide and audit tools often are). Tell the user, and carry on with the jobs that do not need them. The CLI needs no MCP tool.

## Finish

Tell the user what you set up, what you left out, and what they still have to do themselves.
