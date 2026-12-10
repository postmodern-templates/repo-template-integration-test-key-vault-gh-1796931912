# Troubleshooting

## Setup

**mise says the config isn't trusted.** mise won't read a `mise.toml` it hasn't been told to
trust. Run `mise trust` from the repo root, then `mise install`.

**Copier says the destination repository is dirty.** Copier won't copy over or update
uncommitted changes. Commit or stash them, then run it again.

## Releases

**No release PR opens.** In order of likelihood:

- Nothing since the last release bumps the version: `docs:` commits don't, and neither do
  `chore:` commits other than Renovate's. That's expected; see
  [Releasing](releasing.md).
- Actions isn't allowed to open pull requests. Enable **Allow GitHub
  Actions to create and approve pull requests**; see
  [Manual Repo Settings](../reference/manual-repo-settings.md).

**The release PR can't merge because its check never runs.** Each
push a bot makes to the release PR waits for someone to click **Approve and run workflow**; see
[Releasing](releasing.md).

## Dependencies

**Renovate doesn't update a dependency.** Run `mise run renovate-lookup` and check whether the
dependency appears, with the right version, in the `packageFiles with updates` log entry. If it
doesn't, Renovate can't see it; see
[Adding a Dependency or Tool](development.md#adding-a-dependency-or-tool). If it does, check
that the Renovate app has access to this repo.

## Template updates

**`copier update` fails while rendering your project's old version.** See
[Updating from the Parent Template](updating-from-template.md#troubleshooting).
