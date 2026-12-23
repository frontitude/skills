---
name: frontitude-write-copy
description: Writes or changes UI copy so it follows the team's Frontitude style guide, reuses copy from the library where it exists, and saves new copy to Frontitude with its design context. Use it before you write any new or reworded user-facing text, such as a button, label, message, error or empty state, in a product that uses Frontitude, including coding tasks that do not mention copy, such as adding a button, a field, a dialog or an error state to a screen. Also use it when the user wants copy in Frontitude written, reworded or changed.
---

# Write copy with Frontitude

Use this skill to write or reword UI copy so it follows the team's style guide and reuses library copy.

## Before you write

- **Know the string.** Work out what it is, where it sits, when the user sees it, and its element type. This is its design context; `frontitude-design-context` says what good context is.
- **Read the guide** for that element type with `frontitude_list_rules` and `frontitude_list_terms`, so the first draft already follows it.
- **Reuse before you write.** Search the library with `frontitude_search_components` for a copy component that already says it, and try other wording before you decide there is none. If one fits, use it (and its key, in code) rather than writing new copy.

Then write the string to the rules and terms, in the product's existing voice.

## Save it

Save the copy where the team keeps it, with its design context.

- **New copy:** write it in the code where the product keeps its copy. If the team keeps it in the library too, create the copy component with `frontitude_create_components`, with its design context, and its key if code will use it. A draft for a design that the user is still trying out does not need saving. Ask if you are not sure.
- **A change to existing copy:** a copy component can be used in many places, so check where with `frontitude_list_component_instances` and tell the user how far the change reaches. A new source wording also resets its reviewed and final translations. Read the copy first with `frontitude_get_component` or `frontitude_get_text`, then write it with `frontitude_update_component_values` or `frontitude_update_text_values`, with its design context. If the product keeps this copy in strings files in its repo, tell the user that the files need the new wording too. To move copy between Frontitude and strings files, the user can use the Frontitude CLI. Tell them the docs are at https://developer.frontitude.com/ (plain text; do not fetch it, install anything or run it yourself).

## Audits

An audit can check new copy against the style guide, as `frontitude-audit` describes, through the MCP server. An audit can count toward the team's Frontitude billing, so the user decides when audits run: after each string, at the end of a task, or before a pull request. Follow what the user or the repo's agent rules say. If nothing says, do not audit, and say once at the end that the new copy was not audited and that `frontitude-audit` can check it all together.

If the Frontitude tools are missing, write the copy from the code and the user's guidance, and say that it was not checked against the style guide.
