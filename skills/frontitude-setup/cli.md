# Set up the Frontitude CLI

This page was written for `@frontitude/cli` 2.1.0. The CLI can change after it: when this page and the CLI disagree, the CLI wins. `frontitude --help`, `frontitude <command> --help` and the docs at https://developer.frontitude.com/ have the current detail.

The CLI moves copy between Frontitude and a repo's strings files (`pull`, `push`), and audits those files against the style guide (`audit`). It needs Node.js 24 or later, and the Developer CLI integration turned on in the workspace's settings in Frontitude.

What is not obvious from the help:

- **Install it** in the repo or globally, as the user prefers.
- **Sign in** with `frontitude login`. It opens a browser for the user.
- **`frontitude init`** writes `frontituderc.json` (where the copy comes from in Frontitude, and which strings file it goes to), and asks its questions in a terminal prompt. If you cannot answer the prompt, write `frontituderc.json` yourself with what the user chose. For the whole library in one file: `{ "library": true, "projects": [], "folders": [], "filePath": "./src/locales/en.json" }`. A project or folder goes in as `{ "id": …, "name": … }`, with ids from `frontitude_list_scopes` or `frontitude source`.
- **`frontitude workspace set`** picks the workspace when the user belongs to more than one, and **`frontitude audit guides`** picks the style guides that audits use. Both need a terminal: if you cannot run them, ask the user to.
- **Try it** with `frontitude pull --dry-run`, which writes no file.
- **Commit** `frontituderc.json`, and the lock files that `push --update` writes next to the strings files, if the team uses it.

A monorepo with one configuration for each package, and strings split into one file for each key prefix, each have their own setup in the docs. Follow the docs rather than guess.
