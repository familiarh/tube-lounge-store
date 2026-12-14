# Tube Lounge community app store

This repo is an Umbrel community app store, following the layout of the [official community app store template](https://github.com/getumbrel/umbrel-community-app-store). Push it to GitHub, then add its URL in umbrelOS (App Store → ⋯ → Community App Stores).

Layout:

- `umbrel-app-store.yml`: store ID (`tubelounge`) and display name.
- `tubelounge-web/`: the app. The folder name must match the app ID (`tubelounge-web`), and the app ID must start with the store ID.

Before publishing, replace every `TODO-*` value in `tubelounge-web/umbrel-app.yml` and `tubelounge-web/docker-compose.yml`:

- `icon`: a square image URL.
- `developer`, `website`, `repo`, `support`, `submitter`: your details.
- `image`: the container image, already pushed to a public registry.

Port `3917` must not clash with any other app on the same umbrel. Change it if it does.
