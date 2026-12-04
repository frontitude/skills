# Set up a workflow

Only on request. Talk with the user about how they want Frontitude in their work, and add only what they pick. Show each file before you write it, and test what you add once (run the hook, or a dry run of the command).

Things to talk about:

- **When agents write and check copy.** A few lines in the repo's `AGENTS.md`, `CLAUDE.md` or the agent's rule file can say it, for example: "Use the frontitude-write-copy skill for new or changed UI copy. Audit the copy of a change with frontitude-audit before a pull request." Audits can count toward the team's Frontitude billing, so agree how often they run.
- **A git hook** that runs `frontitude audit` before a push. `frontitude audit --help` lists the exit codes, so the hook can tell a failed audit from a broken one.
- **Keeping the strings in sync**, with `frontitude pull` and `frontitude push` in the repo's scripts or in CI.
- **Checks in CI or on pull requests**: see [ci.md](ci.md).
