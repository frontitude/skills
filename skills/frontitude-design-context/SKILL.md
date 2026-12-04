---
name: frontitude-design-context
description: Gives UI copy in Frontitude accurate design context (what each string is, where it shows and when the user sees it) and the element type that fits, such as a button label or an error message, so audits apply the right rules. It improves the context Frontitude guessed from Figma designs, gives context to copy that exists only in code, confirms stale context, and helps the user add an element type when none fits. Use it when the user wants design context or element types added, checked or fixed, when an audit applied the wrong rule, or when an audit stopped or warned because context is missing.
---

# Design context

Design context tells Frontitude what a string is. Its element type decides which rules and terms apply, and its description lets the rules that need context check the string at all. Wrong context gives wrong findings. Missing context gives rules that cannot check the string, or an audit that stops.

## The principle

Give each string the context a careful person would give it after looking at everything you can see: the code that shows it, the design, the product, and the user's answers. Say what the string is, where it sits, and when the user sees it, in one or two plain sentences, and pick the one element type that is true, not the closest guess.

| Weak            | Good                                                                            |
| --------------- | ------------------------------------------------------------------------------- |
| "Error message" | "Shown under the phone number field when the number has too few digits."        |
| "Button"        | "Main button of the invite dialog. Sends the invitation and closes the dialog." |

In code, the place where the string's key is used usually settles it: the screen or component around it, what makes the string show, and what the user does next. When neither the code nor the design settles it, ask the user.

## Two common cases

- **Copy synced from Figma.** Frontitude guesses its context from the design. Those guesses can be wrong or vague. Where you can see how the copy is really used, in the code or the product, make the context more accurate.
- **Copy that exists only in code**, pushed to the library with the CLI or created by an agent. Frontitude has no design to guess from, so it has no context until someone gives it.

`frontitude_list_components` and `frontitude_list_texts` can list the strings with missing context and those with stale context. `frontitude_preview_audit` shows the strings that lack context a rule needs. When there are many, agree with the user where to start. `frontitude_get_component` and `frontitude_get_text` show a string's context now, and whether a person gave it or Frontitude guessed it from the design. Write context with `frontitude_set_design_context`, the description and the element type together.

## Stale context

Context that someone gave stays when the string's value changes, marked stale until someone checks it. If it still fits the new value, send it again to confirm it. If not, write new context.

## When no element type fits

Do not force the closest one. Tell the user, and agree a new element type with them if the kind of text is real and recurring. Create it with `frontitude_manage_element_type`, then add it to the rules and terms that should cover it, with the user, as `frontitude-maintain-style-guide` describes. Another way is a new guide import in the Frontitude web app, which proposes those rule changes itself.

If the Frontitude tools for this are missing, write the context you would give as a list for the user, and say that nothing was saved.
