# Tube Lounge community app store

This repo is an Umbrel community app store, following the layout of the [official community app store template](https://github.com/getumbrel/umbrel-community-app-store). Push it to GitHub, then add its URL in umbrelOS (App Store → ⋯ → Community App Stores).

Layout:

- `umbrel-app-store.yml`: store ID (`tubelounge`) and display name.
- `tubelounge-web/`: the app. The folder name must match the app ID (`tubelounge-web`), and the app ID must start with the store ID.

Before publishing, check that the container image named in `tubelounge-web/docker-compose.yml` (`ghcr.io/familiarh/tube-lounge:0.1.0`) has been pushed to a public registry. The icon is `icon.svg` in the app repo, served from GitHub.

Port `3917` must not clash with any other app on the same umbrel. Change it if it does.

Tube Lounge needs a YouTube API key for search and trending. Put the key in the `tubelounge-web_secrets` volume as `youtube_api_key` (see the Tube Lounge README).
