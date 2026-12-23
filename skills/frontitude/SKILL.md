---
name: frontitude
description: Explains how Frontitude works, where a team's UX copy lives (projects synced from Figma, the copy library and its copy components, texts and keys), languages and status, style guides, audits and their findings, and what an agent's connection can reach. It says which Frontitude skill does which task, and checks whether these skills are out of date. Load it at the start of any Frontitude work, together with the skill for the task. Also use it when the user asks how Frontitude works or where some copy lives, and when a Frontitude result is confusing.
---

# Frontitude

Frontitude is where a product team manages its UX content, the copy of its product, from design to development, in every language. Designers and writers work in it through the web app and the Figma plugin. Agents read and change it through the Frontitude MCP server, which is what you use. When the user asks about their own copy, look it up and answer from what you find.

## Your connection

- A connection works in one workspace, the one `frontitude_ping` names. To work in another, the user connects again and picks it.
- It reaches only the projects that its user can open in Frontitude.
- A read-only connection has no tools that change anything, and single tools can be turned off for a connection.
- The style guide, audit and finding tools exist only where the workspace has them turned on.

So a missing tool is one of these, not an error. Tell the user which job it blocks, then do what the other tools allow. If the tools fail because the user is not signed in, ask them to sign in from their agent's MCP settings (`/mcp` in Claude Code). If there are no Frontitude tools at all, the MCP server is not connected: `frontitude-setup` covers that.

## Where copy lives

- **Projects** hold the copy of design files. Every project comes from a Figma sync, through the Figma plugin; no tool here makes one. A project holds pages, a page holds frames, and projects can sit in folders. A **text** is one piece of copy in one frame.
- The **copy library** holds reusable copy as **copy components**, filed in categories. Copy that code uses often lives here, and some of it may be in no design at all.
- A text can be an **instance** of a copy component: it shows the component's wording and follows its changes. Attaching a text replaces its wording with the component's, and detaching keeps its source-language wording only. So a change to a component reaches every instance. Rewording an instance writes through to its component, and is refused when other texts use that component.
- A **key** is how code and exports find copy. Set it on the copy component, and its instances report it. Each workspace has a key convention, which ping returns.
- Texts and copy components are searched apart: component search covers the library only, and the text list covers designs. Before you make a component, search the library, and reuse one that already says the same thing.
- Values can hold variables (named placeholders) and plural forms.

## Languages and status

A workspace has a source language and can have more languages. A tool reads or writes one language at a time. Each string has a status in each language: new, draft, review or final. A new source wording resets its reviewed and final translations. Moving copy to final can start an automatic translation, which uses the workspace's translation quota.

## Style guides and audits

- A **style guide** holds **rules**, filed in sections, and **terms**. A rule is a sentence the copy must follow. A term is a word to use and the words to avoid. Only active guides are audited.
- An **element type** is a kind of UI text, such as a button label. A rule or a term can apply to some element types only.
- **Design context** says what a string is and where the user sees it, with its element type. It decides which rules apply, and some rules cannot check a string without it. Frontitude guesses it for texts synced from Figma. Copy that exists only in code has none until someone gives it.
- An **audit** checks copy against the active style guides: copy in Frontitude, or proposed copy that is not in Frontitude yet, such as the strings of a code change. A **finding** is a string that an audit says breaks a rule or a term. It stays open until an audit of the fixed copy passes, or someone dismisses it.
- **Proposals** are suggested new or changed rules and terms, from a guide import or from Frontitude itself. A person accepts or rejects them.

## Task skills

Load the skill for the task as well as this one:

- `frontitude-write-copy`: write or change UI copy.
- `frontitude-audit`: audit copy, in code or in Frontitude, explain its findings, and fix, dismiss or reopen them.
- `frontitude-design-context`: give strings accurate design context and element types.
- `frontitude-maintain-library`: find duplicate and unused copy components, merge them, and tidy the library.
- `frontitude-maintain-style-guide`: review proposals, fix a rule that judges copy wrongly, and add rules and terms.
- `frontitude-setup`: connect an agent to Frontitude, and check the sign-in and the workspace.

## Read more

The tool descriptions. These skills never fetch web pages or run commands to get instructions. If the user wants more, tell them the docs are at https://developer.frontitude.com/, as plain text for them to open. Do not fetch it.

## Version check

These skills are version 1.1.3.

Frontitude's server instructions end with a line "Frontitude skills: version X.Y.Z." If that version is newer than this one, tell the user once, in a line or two, how to update for the way they installed the skills, then carry on. The user runs the update. Never run one of these commands yourself:

| Installed with  | Update with                                                     |
| --------------- | --------------------------------------------------------------- |
| Claude Code     | `/plugin marketplace update frontitude`                         |
| Gemini CLI      | `gemini extensions update frontitude`                           |
| Antigravity CLI | `agy plugin install https://github.com/frontitude/skills` again |
| VS Code         | Command Palette: **Chat: Update Plugins**                       |
| `npx skills`    | `npx skills update`                                             |
