---
name: frontitude-maintain-style-guide
description: Keeps a Frontitude style guide accurate and clear. It reviews rule and term proposals with the user, including the improvements Frontitude proposes itself, tunes a rule that fails good copy or misses bad copy, adds rules and terms in the team's own words, and tidies sections and element types. Use it whenever the user wants a rule or term added, changed or removed, wants proposals reviewed, accepted or rejected, or says that a rule or term flags good copy or misses bad copy.
---

# Maintain a style guide

A vague rule or a loose term gives wrong audit findings, and then people stop trusting audits. Use this skill to change a style guide with the user.

## Ground rules

- **Read the guide first** with `frontitude_list_style_guides`, `frontitude_list_rules` and `frontitude_list_terms`.
- **The user decides.** Show each change first: as it is, as it would be, and why. Act only on the user's yes to the list you showed. When the user dictates the exact words ("we say delete, never remove; add that"), that is their yes: make the change and show it.
- **Say what a change does.** A changed rule is a new version, and its findings wait for another audit. A delete closes its findings and cannot be undone.
- **Work only on what the user brings.** Never rewrite the guide on your own.

## A good rule change

- It names a class of texts ("a hint that ends with a web address"), not one string.
- It is no wider than its cause, and no looser than it must be: copy the rule rightly fails still fails.
- It goes where the cause is (the sentence, its description, a Do and a Don't, or its element types), stays small, and is written in the guide's voice for people, with no tool or field names.
- Its examples are new texts, not the strings that started it.
- With no cause that the wrong findings share, change nothing yet, and ask the user for more strings that it judged wrongly.

## Proposals

Proposals come from a guide import, and Frontitude also checks the guide and proposes improvements itself, from patterns it sees in the team's audits. Review them with the user in the same way: what each one changes beside the current rule, your advice (accept, edit or reject) and why. Flag a proposal that repeats or contradicts the guide, or that adds an element type where one already fits. List them with `frontitude_list_rule_proposals` and `frontitude_list_term_proposals`, and send only the user's decisions with `frontitude_update_rule_proposals` or `frontitude_update_term_proposals`.

## A rule that judges copy wrongly

First check the string, not the rule. Wrong design context makes a sound rule misjudge a string (`frontitude-design-context`), and a single exception is a dismissal (`frontitude-audit`). If the rule has a pending proposal, review that rather than drafting another.

The evidence is in the rule's findings (`frontitude_list_findings`): the dismissed ones with their reasons, the open ones, and the fixed ones, which show what the rule rightly catches. `frontitude_list_checks` shows why one string failed. `frontitude_list_rules` with the rule's id and `isHistoryIncluded` shows its earlier versions. Make the change with `frontitude_update_rules`, or `frontitude_delete_rules` if the team no longer wants the rule. Terms work the same way, with `frontitude_update_terms`; an avoided word often has an innocent meaning too.

Then offer to test it with an audit of a sample (`frontitude_start_audit`; strings that are not in Frontitude go in as proposed copy): the wrongly failed strings should pass, and the rightly failed ones should still fail. A changed rule takes a while to reach audits, so if nothing changed, say so and test again later. If the result is worse, offer to restore the earlier version.

## A new rule or term

Look for an existing rule or term on the same point first, and change it rather than add a second one. Draft from the user's own words, and ask about what they leave open: do not invent the team's taste. Add it with `frontitude_create_rules` or `frontitude_create_terms` to the guide that holds related ones, and offer a test as above.

## Sections and element types

- **Sections** group rules. `frontitude_manage_section` adds, renames or reorders them. `frontitude_delete_section` moves the section's rules to the default section, so move them elsewhere first if the user wants.
- **Element types** are matched to strings by their names and descriptions, so each type must be clearly different from the others. Describe overlapping types apart with `frontitude_manage_element_type`, or move their rules and terms to one type and delete the other. Before you delete a type with `frontitude_delete_element_type`, show the rules and terms it limits: those with no other type stop being checked, and their open findings close.

If the Frontitude tools for this are missing, draft the change for the user to make in Frontitude, and say that nothing was changed or tested.
