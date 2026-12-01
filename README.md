# Nuclear Mini Player Mobile

A mobile-friendly mini player plugin for [Nuclear](https://github.com/nukeop/nuclear), based on [Nuclear Mini Player](https://github.com/visadaking/nuclear-mini-player).

It provides a compact player UI with synced lyrics, queue and playlist access, theme sync, and resilient host-API integration, adapted for mobile-friendly use.

## Features

- **Synced lyrics** with multiple providers and automatic fallback
- **Queue and playlist access** from the mini player
- **Theme sync** with Nuclear
- **Media controls and seek** for playback control
- **Mobile-friendly layout** with touch-oriented targets
- **Ambient artwork glow** that follows the current track

## Installation

### From Nuclear plugin store

Once published in the [Nuclear plugin registry](https://github.com/NuclearPlayer/plugin-registry), install it from Nuclear's plugin store.

### Manual install / development

1. Clone or download this repository.
2. In Nuclear, open the **Plugins** / **Installed** tab and click **Add Plugin**.
3. Select the folder containing `package.json` and `index.js`.

## Release packaging

The plugin registry expects a GitHub release with a `plugin.zip` asset. The zip should contain the built plugin files at the root level (at minimum `index.js` and `package.json`).

This repository includes a GitHub Actions workflow at `.github/workflows/release.yml` that creates `plugin.zip` and attaches it to GitHub releases for `v*` tags.

## License

[GPL-3.0-only](LICENSE)
