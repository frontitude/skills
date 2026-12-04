# Frontitude in CI

Only on request, and only what the user picks. Pipelines differ a lot, so agree the shape with the user, keep it small, and follow the docs at https://developer.frontitude.com/ and `frontitude <command> --help` for the detail.

Common uses:

- **Audit the copy of each change.** A CI step runs `frontitude audit` on the strings files. The job signs in with `--access-token`, kept as a CI secret.
- **A check on pull requests**, through the Frontitude GitHub App: a GitHub Actions job runs `frontitude audit --github` (the job needs `permissions: id-token: write`), and the App posts the result on the commit as a check. If the check is required, a job that runs when the strings did not change calls `frontitude audit skip --github`, so the check does not wait.
- **Push copy after approval.** A job runs `frontitude push` when a change is merged, so new copy reaches Frontitude only after review.

Run the new job once, or a dry run of its command, and tell the user the result.
