---
name: frontitude-audit
description: Audits UI copy against the team's Frontitude style guides and works through the findings with the user. The copy can be the strings of a code change, a folder or a whole repo, copy in Frontitude (a page, a frame, chosen texts or copy components, or the whole library), or any draft the user has. It explains why a string was flagged, fixes the copy, and dismisses or reopens findings. Use it whenever the user wants copy checked, reviewed, proofread or audited against the style guide, asks whether copy is on-brand, asks about an audit result or a finding, or wants findings fixed, dismissed or reopened.
---

# Audit copy

An audit checks copy against the workspace's active style guides and returns findings: the strings that break a rule or a term. Only where the strings come from, and where a fix goes, change with the target.

An audit can count toward the team's Frontitude billing, so run one when the user wants a check, at the times they choose. You cannot see what an audit costs, so do not guess a price, and do not refuse an audit the user asks for. To continue earlier work on copy in Frontitude, start from its open findings with `frontitude_list_findings`.

## The target

- **Copy in code.** By default, the strings that the current change adds or changes. The user can name a folder or the whole repo instead. Check only what a person reads, not identifiers, logs, comments or test data.
  - Where the repo has strings files (the files that `frontitude push` and `frontitude pull` use), audit the strings in them: that is the copy Frontitude can track. A whole repo or a large set goes through `frontitude audit --format json`, which sends no design context. A small set goes through `frontitude_start_audit` as proposed copy, each string with its key and its design context (`frontitude-design-context` says what good context is).
  - Strings hard-coded in the code are outside what Frontitude can track. Where the repo has strings files, list the hard-coded ones, suggest moving them into the strings files first (`frontitude-setup` covers that), and audit them only if the user asks. Where it has none, audit them as proposed copy, and mention that strings files would let Frontitude track them.
- **Copy in Frontitude.** A page or a frame (`frontitude_list_scopes` or `frontitude_get_project_structure` gives the id), chosen texts or copy components, or the whole library. Audit a large project page by page.
- **Any other copy**, such as a draft the user pastes or a design in another tool: audit it as proposed copy.

## Run it

- For copy in Frontitude, preview first with `frontitude_preview_audit`, and read the plan with `frontitude_get_audit`. It shows which strings lack the design context a rule needs. Give them context first, or the audit can stop.
- `frontitude_start_audit` runs in the background, usually for less than a minute. Read it with `frontitude_get_audit` about every 10 seconds until it has ended. Stop a run the user no longer wants with `frontitude_stop_audit`.

## Report

Say in a few lines whether it passed, failed or stopped, with the counts. Then give each string with findings: where it is (a file and line, or its place in Frontitude), the rule or term it breaks, and a suggested fix. Name the strings that could not be checked, and why. When the user asks why a string was flagged, `frontitude_list_checks` shows each check of it.

## The findings

Work through them with the user.

- **Fix the copy** where it lives: the strings file, or the text or component in Frontitude (`frontitude-write-copy`). In code, fix only when the user asks. Then audit the fixed strings again.
- **Dismiss a finding** with `frontitude_set_finding_status` and the reason kind that fits. Add a note when the user gave a reason in their own words, because the reasons are used to improve the rules. Never write a filler note such as "the user asked". The kind `other` needs a note, so if no other kind fits, ask the user why. A dismissal covers every other copy of the same string for the same rule or term, so say so. The same tool reopens a finding.
- **The rule itself is wrong**, not the string: `frontitude-maintain-style-guide` covers that.

## Your own reading

If the user asks you to judge copy against the style guide yourself, read the rules and terms with `frontitude_list_rules` and `frontitude_list_terms`, and do it. Say that it is your reading, not a Frontitude audit.

If the audit tools are missing from this connection only, `frontitude audit` can still run in a repo set up for the CLI (the user signs in with `frontitude login`). If neither can run, say that no audit ran.
