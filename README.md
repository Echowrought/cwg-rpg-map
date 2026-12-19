# cwg-rpg-map
CWG RPG, a Warcraft III map by Echowrought Games

## Homepage download

The **Sync map download to homepage** workflow runs when a stable release is published or a prerelease is promoted, and when a release is explicitly made Latest. It checks GitHub's Latest release twice, 30 seconds apart. Both checks must agree on the release and its map asset and, for release events, match the event tag. Otherwise the workflow fails without updating the site. Publish the release with its `.w3x` asset already uploaded. Run the workflow manually to sync the current Latest without a release event.

Before enabling the workflow, merge the homepage change that adds `src/map-release.js` to `Echowrought/cwg2-homepage`. Install a GitHub App on **only** `cwg2-homepage` with **Contents: read and write**. Set `HOMEPAGE_SYNC_APP_CLIENT_ID` as an Actions variable and `HOMEPAGE_SYNC_APP_PRIVATE_KEY` as an Actions secret in this repository. The workflow commits the confirmed map URL to `cwg2-homepage/main`, which triggers its Cloudflare deploy.
