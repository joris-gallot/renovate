# renovate

Self-hosted Renovate for the repos of the `joris-gallot` account, run from GitHub Actions.

## How it works

- `.github/workflows/renovate.yml` runs every 6 hours (also manual). It authenticates as the `joris-gallot-renovate` GitHub App (secrets `RENOVATE_BOT_APP_CLIENT_ID` and `RENOVATE_BOT_APP_PRIVATE_KEY`), so pull requests come from the app's bot user and trigger CI.
- The app is installed on selected repos only (GitHub → Settings → Applications → `joris-gallot-renovate` → Configure). Renovate autodiscovers the `joris-gallot/*` repos the app can access (forks and archived repos are skipped), so a new repo needs both: the app added to it, and a Renovate config (`renovate.json`, `.github/renovate.json`...). No onboarding PR is ever opened.
- `default.json` is the shared preset. A repo opts in with:

  ```json
  {
    "$schema": "https://docs.renovatebot.com/renovate-schema.json",
    "extends": ["github>joris-gallot/renovate"]
  }
  ```

  and adds its own `packageRules` there when needed.
- This repo is itself processed (`renovate.json` extends `local>joris-gallot/renovate`). `.github/workflows/ci.yml` validates the configs and lints the workflows; it is also the non-`renovate/` check Renovate needs before it automerges anything here.
- The Mend-hosted Renovate app must stay off for these repos: both would push to the same `renovate/*` branches.
- Repos in the `Kinora-dev` and `reviu-dev` orgs have their own per-repo workflow and are not covered here.

## Debugging

- `gh run list -R joris-gallot/renovate -w Renovate` then `gh run view <id> -R joris-gallot/renovate --log` (or `--log-failed`).
- Rerun on one repo with debug logs and no changes:
  `gh workflow run Renovate -R joris-gallot/renovate -f repository=<name> -f logLevel=debug -f dryRun=true`
- A repo missing from `Autodiscovered repositories` in the logs isn't one the app is installed on. A run with `-f repository=<name>` can still read a public repo the app isn't installed on, but can't push to it.
