# Release Process

Releases are made from `main` with [release-it](https://github.com/release-it/release-it).

1. Make sure CI is passing on `main`, and that your local copy is current with no uncommitted changes:

    ```bash
    git checkout main
    git pull
    pnpm install
    ```

1. Log in to npm, if you aren't already (check with `npm whoami`):

    ```bash
    npm login
    ```

1. Run the release with `major`, `minor` or `patch`. Dropping a Node version is a `major` release.

    ```bash
    pnpm release major
    ```

    Add `--dry-run` to preview the release without changing anything.

This runs lint and tests, then asks before each step: publishing to npm, committing and tagging the new version, pushing to GitHub, and creating the GitHub release. The GitHub release opens in your browser with the changes since the last release filled in (dependency bumps are left out), so you can edit the notes before publishing.
