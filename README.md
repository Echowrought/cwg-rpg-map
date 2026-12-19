# cwg-rpg-map
CWG RPG, a Warcraft III map by Echowrought Games

## Homepage download

The **Sync map download to homepage** workflow runs when a stable release is published or a prerelease is promoted, and when a release is explicitly made Latest. Every run checks GitHub's Latest release twice, 15 seconds apart. If the checks disagree on the release or its map asset, the workflow fails without updating the site. If the homepage already has the confirmed release, the workflow exits without a commit. Publish the release with its `.w3x` asset already uploaded. Run the workflow manually to sync the current Latest without a release event.

Before enabling the workflow, merge the homepage change that adds `src/map-release.js` to `Echowrought/cwg2-homepage`. Install a GitHub App on **only** `cwg2-homepage` with **Contents: read and write**. Set `HOMEPAGE_SYNC_APP_CLIENT_ID` as an Actions variable and `HOMEPAGE_SYNC_APP_PRIVATE_KEY` as an Actions secret in this repository. The workflow commits the confirmed map URL to `cwg2-homepage/main`, which triggers its Cloudflare deploy.
