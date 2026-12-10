# Notes for AI Agents

## Git workflow

- Write commit messages as `type: summary` (Conventional Commits, enforced by
  `.config/committed.toml`), with the subject at most 72 characters. Add a short body only
  when it explains rationale the diff doesn't show.

## Renovate `schedule` cron syntax is not standard cron

Renovate's `schedule` option (in `renovate.json`)
looks like 5-field cron, but Renovate reads it differently on every platform:

- The minutes field **must** be `*`. Renovate has no minute-level granularity, and a schedule
  that restricts minutes is invalid.
- A schedule defines an allowed **time window**, not a trigger time. Renovate runs on its own
  polling cadence, outside this project, and acts only inside the window. The Mend-hosted app
  runs every few hours, so it can skip a one-hour window entirely; keep the window a full day.

So `"* * 1 * *"` is the correct form for "once a month, on the 1st". Don't change it to
`"0 0 1 * *"`: that restricts the minutes field, which Renovate rejects.

Reference: <https://docs.renovatebot.com/key-concepts/scheduling/>

## Tooling

`mise.toml` pins every dev tool; run them as `mise x -- <tool>`, not from `PATH`. prek's Git
hooks (`.config/prek.toml`) run the linters and formatters on every commit and check the commit
message. Fix what they report instead of bypassing them with `--no-verify`.

## Managed files

Tooling writes these; don't edit them by hand:

- `.config/copier-answers.yml`: Copier's record of this project's answers.
- `CHANGELOG.md` and `.config/knope-current-version.json`: Knope updates both when it prepares
  a release.
- The README's lifecycle notice: set by the `lifecycle` answer; change it with
  `mise run set-lifecycle`.

Files from the parent template change through `mise run copier-update`. A local edit to one is
kept, but every later update has to merge around it.

## Documentation

Docs live in `docs/` and are built with Zensical. Add every new page to `nav` in
`zensical.toml`.
