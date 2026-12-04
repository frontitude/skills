---
name: frontitude-maintain-library
description: Keeps a Frontitude copy library healthy. It finds duplicate copy components (exact and near), unused components, design texts that should use a library component, missing keys, and stray categories and statuses, proposes merges and other fixes, and makes each change only after the user says yes. Use it when the user asks about the state of their copy library or wants it cleaned up, such as duplicate or unused components, components to merge, or components with no key.
---

# Maintain the copy library

A good copy library has one copy component for each piece of meaning, every component in use, design texts attached to a component wherever the same copy is reused, a key in the workspace convention on every component that code uses, and categories and statuses that match how the copy is used. Use this skill to find where a library falls short, and fix it with the user.

## Ground rules

- **Agree the scope first.** A library can be large: size it with `frontitude_count_scope`, and agree with the user where to start, such as one category.
- **Report, then act on the user's yes.** Group what you find by problem, one line per item with the change you propose. Act only on the user's yes to the list you showed, item by item or for a group they name.
- **Show the reach before a change.** `frontitude_list_component_instances` shows where a component is used in designs. In a repo, also search the code for its key, and ask whether another app or repo uses it. A delete or a merge cannot be undone.

## Duplicates

`frontitude_list_duplicate_components` lists the groups of components with the same copy, with the one Frontitude suggests to keep. Near duplicates, which say the same thing in other words, take judgement: find them with `frontitude_search_components`, and decide with the user. The same words in different places may not be a duplicate.

Merge a group with `frontitude_merge_components`. The kept component keeps its copy, translations and key. Every text that used the others becomes an instance of it, and their comments move to it. The others are deleted with their own translations and history. Before a merge, agree with the user which component to keep, and say what is lost when the translations differ. In a repo, change the code to the kept component's key.

## Other fixes

- **Unused components**, with no instances in Frontitude: report them, but do not delete them. Frontitude cannot see every place that uses a key, such as other repos, apps or exported files. If the user still asks for a delete, tell them this first, and delete with `frontitude_delete_components` only the components they name.
- **Design texts** that say what a component says: attach them with `frontitude_attach_texts`. They take the component's wording and key, so check that the wording matches first.
- **Keys**: `frontitude_set_unique_key`, in the convention that `frontitude_ping` returns.
- **Categories**: `frontitude_move_components`.
- **Statuses**: `frontitude_set_status`. Moving copy to final can start an automatic translation that uses the workspace's translation quota, so say so first.

If the Frontitude tools for a change are missing, report what you found and propose the changes for the user to make in Frontitude.
