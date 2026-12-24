---
name: frontitude-setup
description: Connects an agent to Frontitude and checks the sign-in and the workspace. Use it when the user wants Frontitude connected or checked, when no Frontitude tools are available, when a Frontitude tool fails because the user is not signed in, or when the user asks which workspace the agent works in.
---

# Connect to Frontitude

Use this skill to connect an agent to Frontitude and to check the connection.

## Connect

Call `frontitude_ping`. If it answers, tell the user which workspace the connection works in, and ask whether that is the right one.

If there are no Frontitude tools at all, the Frontitude MCP server is not connected. The plugin includes it. With the skills alone, tell the user to add the remote server `https://mcp.frontitude.com/mcp` in their agent's MCP settings, and that the guides are at https://developer.frontitude.com/mcp/connecting. The user makes that change, not you.

If the tools fail because the user is not signed in, ask them to reconnect Frontitude in their agent's connectors and sign in again in the browser. The guide for their agent is at https://developer.frontitude.com/mcp/connecting. If some tools are missing, the feature is off in this workspace or not granted to this connection (the style guide and audit tools often are). Tell the user, and carry on with the jobs that do not need them.

## More

To move copy between Frontitude and strings files in a repo, the user can use the Frontitude CLI. Tell them the docs are at https://developer.frontitude.com/ (plain text; do not fetch it or run anything yourself).

## Finish

Tell the user what you checked, and what they still have to do themselves.
