# upkeep

Shared maintenance automation for dvjn projects: a Renovate preset and
reusable workflows that run Renovate and release-please as the `dvjn-upkeep`
GitHub App.

## What's here

- `renovate/preset.json`: the Renovate preset. It pins action and image versions,
  groups weekly updates by area, keeps majors and language toolchains in their
  own PRs, and gives what ships in the binary the `deps` commit type, so
  release-please lists it under Dependencies.
- `.github/workflows/renovate.yml`: reusable workflow that runs Renovate on
  the calling repository.
- `.github/workflows/release-please.yml`: reusable workflow that runs
  release-please on the calling repository, with that repository's config.
- `.github/workflows/upkeep.yml`: this repository's own caller. It uses the
  reusable workflows from the same commit, so main always runs what main
  contains.

## Using it in a project

1. Install the `dvjn-upkeep` app on the repository.
2. Add its private key as the `UPKEEP_APP_PRIVATE_KEY` secret:

   ```sh
   gh secret set UPKEEP_APP_PRIVATE_KEY -R dvjn/<repo> < dvjn-upkeep.private-key.pem
   ```

3. Extend the preset in `renovate.json`, adding only what the project needs on
   top:

   ```json
   {
     "$schema": "https://docs.renovatebot.com/renovate-schema.json",
     "extends": ["github>dvjn/upkeep//renovate/preset"]
   }
   ```

4. Call the workflows, pinned to a release, passing only the app key rather
   than `secrets: inherit`. Renovate keeps the pin current through the
   `github actions` group:

   ```yaml
   name: upkeep

   on:
     schedule:
       # Fridays at 18:00 IST
       - cron: "30 12 * * 5"
     push:
       branches: [main]
     workflow_dispatch:

   permissions:
     contents: read

   jobs:
     renovate:
       if: github.event_name != 'push'
       uses: dvjn/upkeep/.github/workflows/renovate.yml@<sha> # vX.Y.Z
       secrets:
         UPKEEP_APP_PRIVATE_KEY: ${{ secrets.UPKEEP_APP_PRIVATE_KEY }}

     release-please:
       if: github.event_name != 'schedule'
       uses: dvjn/upkeep/.github/workflows/release-please.yml@<sha> # vX.Y.Z
       secrets:
         UPKEEP_APP_PRIVATE_KEY: ${{ secrets.UPKEEP_APP_PRIVATE_KEY }}
   ```

5. Keep `release-please-config.json` and `.release-please-manifest.json` in
   the project: release type and package name differ per project. List `deps`
   as a visible changelog section so dependency updates reach the release
   notes. For a project's first release, set `"initial-version": "0.1.0"`
   alongside `bump-minor-pre-major`; without it release-please starts at
   1.0.0.

`release-please.yml` outputs `release-created` and `tag-name` for callers that
publish artifacts in the same run.

## Checks

`mise run check` lints the workflows and validates the Renovate configs, as CI
does.
