# Features

What this project gets from its parent template, [Postmodern Repo Template](https://github.com/postmodern-templates/repo-template).

## Core

### Support for Template Updates

[Copier](https://github.com/copier-org/copier) keeps projects in sync with their parent template. A scheduled GitHub Actions workflow checks for new template releases, and `mise run copier-update` applies them. See [Updating from the Parent Template](../maintaining/updating-from-template.md).

### Project Lifecycle

This project's lifecycle state (currently Pre-Alpha) drives a managed notice at the top of the README. Lifecycle only moves forward (Pre-Alpha to Alpha to Beta to Stable); Inactive is reachable from any state. Change it with `mise run set-lifecycle`.

### AI Agent Instructions

An `AGENTS.md` describes the project's conventions for AI coding agents.

### Code Coverage Reporting

PR validation publishes a Cobertura `coverage.xml` from the repo root to [Codecov](https://about.codecov.io/). Your own test command produces the file.

### Azure Key Vault Secrets

CI reads its secrets from an Azure Key Vault at run time instead of from platform secrets, signing in through a federated identity, so no Azure credential is stored in GitHub. See [Azure Key Vault](../secret-management/azure-key-vault.md).

## Repository Management

- Repo settings and branch protection (on GitHub, applied from `.github/settings.yml` by [gh-settings](https://github.com/noirbizarre/gh-settings)); see [Manual Repo Settings](manual-repo-settings.md)
- Creation of useful non-default issue labels: `awaiting pr` and `blocked`
- [CodeQL](https://codeql.github.com/) code scanning and private vulnerability reporting are enabled
- Contributor management and crediting via [All Contributors](https://allcontributors.org/)
- Dependency updates via the [Renovate](https://www.mend.io/renovate/) [GitHub Marketplace App](https://github.com/marketplace/renovate/)
- `mise run renovate-lookup`, a local Renovate dry run that shows which dependencies it detects before you push
- A monthly repo health check that link-checks the whole repo
- Each scheduled workflow re-enables itself on each scheduled run, so GitHub doesn't disable it after 60 days without repo activity
- Notifications via [Apprise](https://github.com/caronc/apprise) (Slack, Teams, email, and many more) when a template update is available; they read the secrets they need from Key Vault (see [Secrets and Tokens](token-permissions.md))

## Documentation

Documentation is set up with [Zensical](https://zensical.org/), the successor to the end-of-life [mkdocs-material](https://squidfunk.github.io/mkdocs-material/).

- Published to GitHub Pages: built and versioned for each release, keeping earlier versions
- Local preview via `mise run docs-server`
- Starter pages for prerequisites, releasing, updating from the parent template, secrets, and manual repo settings

## Code Management and Formatting

- Repo-local dev tool installation via [mise](https://github.com/jdx/mise), with tool caches kept under `.cache/`; see [Development](../maintaining/development.md)
- Linting and formatting on every commit via [prek](https://prek.j178.dev/):
    - Commit message linting via [committed](https://github.com/crate-ci/committed)
    - GitHub Actions linting via [actionlint](https://github.com/rhysd/actionlint)
    - `.github/settings.yml` validation via [gh-settings](https://github.com/noirbizarre/gh-settings); PR Validation also reminds you to apply a changed file after merging
    - Link checking via [lychee](https://github.com/lycheeverse/lychee)
    - Markdown linting via [rumdl](https://github.com/rvben/rumdl)
    - Shell script linting via [ShellCheck](https://github.com/koalaman/shellcheck)
    - Spell checking via [typos](https://github.com/crate-ci/typos)
    - TOML linting and formatting via [Tombi](https://github.com/tombi-toml/tombi)
    - YAML linting via [ryl](https://github.com/owenlamont/ryl)
    - General hygiene: merge conflict markers, trailing whitespace, final newlines, byte order marks, LF line endings, and filename case conflicts

## CI/CD

- PR validation: the PR title must be a [Conventional Commit](https://www.conventionalcommits.org/), and prek runs against every file the PR changes
- Version number calculation, changelog updating, releasing, and tagging via
  [Knope](https://knope.tech/): each push to `main` updates a release PR, and merging it publishes the release; see [Releasing](../maintaining/releasing.md)
- A manually triggered prerelease (alpha, beta, or rc) workflow
- Third-party actions are pinned to commit SHAs, and Renovate keeps those pins current

## Support Files

- `.gitignore`, set to ignore macOS `.DS_Store` files, Windows `Thumbs.db` files, and tool caches
- `CHANGELOG.md`, maintained by Knope
- `AGENTS.md`, instructions for AI coding agents
- `CODE_OF_CONDUCT.md`, derived from [The Contributor Covenant](https://www.contributor-covenant.org/)
- `CONTRIBUTING.md`, a guide for first-time contributors
- Issue forms for bug reports, feature requests, and questions, plus a chooser link for private vulnerability reports
- A pull request template reminding contributors that PR titles must be Conventional Commits
- `LICENSE`, a copy of the [MIT License](https://choosealicense.com/licenses/mit/)
- `README.md`, laid out for a product
- `SECURITY.md`, pointing vulnerability reports to GitHub's private reporting

## Editor Configuration

[Visual Studio Code](https://code.visualstudio.com/) settings and extension recommendations are included.
