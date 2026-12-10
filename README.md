# FileDrop Client

**A cross-platform desktop companion for discovering FileDrop servers on your local network.**

FileDrop Client scans for servers advertising the shared mDNS/DNS-SD service, displays their name and network address, checks that each server is responding, and opens the selected server in your system browser.

It is intentionally a **discovery launcher**, not a file-transfer engine or an embedded browser. The server provides the file interface; the client helps you find it.

<div align="center">

[Quick start](#quick-start) · [Development](#development) · [Builds](#builds) · [Protocol](docs/protocol.md) · [Contributing](#contributing) · [Issues](https://github.com/GreenEnergy1/filedrop-client/issues)

</div>

## Features

- Discover FileDrop servers on the local network using mDNS/DNS-SD.
- Display each server's friendly name, stable ID, and address.
- Check server availability through the shared `/healthz` endpoint.
- Open a selected server's web interface in the default system browser.
- Package the Electron app for Windows, macOS, and Linux.

## Quick start

### Requirements

- Node.js 22.12 or newer
- npm
- A local network that permits multicast DNS discovery
- A running FileDrop or FileDrop BitTorrent Server instance to discover

### Run locally

From the repository root:

```sh
npm install
npm start
```

Launch the app and press **Scan** to search the current LAN. Firewalls, guest Wi-Fi, VPNs, VLANs, or client isolation may block multicast discovery. A server can still be reachable by address even when it does not appear in the scan.

## Builds

Run packaging on the target operating system; cross-building is not guaranteed.

```sh
npm run dist:win
npm run dist:mac
npm run dist:linux
```

Build artifacts are written to `dist/`. macOS signing and notarization are not configured yet.

### Continuous integration

GitHub Actions builds Windows, macOS, and Linux packages independently on native runners for pushes to `main`/`master`, pull requests, version tags (`v*`), and manual runs. Download build outputs from the workflow run's **Artifacts** section. Artifacts are retained for 14 days.

These are unsigned development builds. macOS signing and notarization are not configured.

## Server compatibility

The client follows the shared FileDrop protocol and is designed to work with both:

- [FileDrop](https://github.com/GreenEnergy1/filedrop) — regular HTTP file server
- [FileDrop BitTorrent Server](https://github.com/GreenEnergy1/filedrop-bittorrent-server) — HTTP server with torrent generation and optional qBittorrent seeding

See [docs/protocol.md](docs/protocol.md) for the mDNS/DNS-SD metadata, health-check contract, browser handoff, and integration-test checklist.

## Platform notes

Electron supports Windows, macOS, and Linux desktop packaging. Android is not an Electron target; a future Android client would need a separate mobile runtime and platform-specific discovery implementation while remaining compatible with the shared server protocol.

## Contributing

We'd love to make FileDrop Client better with the community. Bug reports, UX feedback, documentation, and code contributions are all welcome.

1. Check the [open issues](https://github.com/GreenEnergy1/filedrop-client/issues) or open one to discuss a bug or proposed feature.
2. For larger changes, start with an issue so we can agree on the design before work begins.
3. Keep pull requests focused, include a clear summary, and describe how you tested the change.
4. Preserve compatibility with the shared server protocol unless a change is coordinated across the ecosystem and documented.
5. Avoid committing generated packages, credentials, or machine-specific configuration.

A small fix, a test, or a thoughtful issue is a perfectly good first contribution.

## Project scope

This repository contains the Electron desktop discovery client only. The server-side file listing, downloads, torrent generation, and optional qBittorrent integration belong to the server repositories.

- [FileDrop server](https://github.com/GreenEnergy1/filedrop)
- [FileDrop BitTorrent Server](https://github.com/GreenEnergy1/filedrop-bittorrent-server)
- [Ecosystem architecture](https://github.com/GreenEnergy1/filedrop/blob/main/docs/ecosystem-architecture.md)

## License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and distribute the software in accordance with its terms.
