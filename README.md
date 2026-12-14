# Tube Lounge community app store

This repo is an Umbrel community app store, following the layout of the [official community app store template](https://github.com/getumbrel/umbrel-community-app-store). Push it to GitHub, then add its URL in umbrelOS (App Store → ⋯ → Community App Stores).

Layout:

- `umbrel-app-store.yml`: store ID (`tubelounge`) and display name.
- `tubelounge-web/`: the app. The folder name must match the app ID (`tubelounge-web`), and the app ID must start with the store ID.

Before publishing, check that the container image named in `tubelounge-web/docker-compose.yml` (`ghcr.io/familiarh/tube-lounge:0.1.0`) has been pushed to a public registry. The icon is `icon.svg` in the app repo, served from GitHub.

Port `3917` must not clash with any other app on the same umbrel. Change it if it does.

## Invidious (self-hosted, for Tube Lounge)

`tubelounge-invidious/` runs Invidious, its companion service (which fetches video streams) and PostgreSQL. It has no secrets in this repo. On first start, an `init` service generates random keys into a shared volume, and the other services read them from there. Nothing needs editing before install.

Once it runs, set Tube Lounge's `INVIDIOUS_URL` to this instance's address on your network (for example `http://<umbrel-ip>:3918`). The Tube Lounge compose file still points at the public instance until you change it.

Upstream: [iv-org/invidious](https://github.com/iv-org/invidious) and [iv-org/invidious-companion](https://github.com/iv-org/invidious-companion). I checked the generated config files locally, but I have not run the containers, so expect fixes after the first install.
