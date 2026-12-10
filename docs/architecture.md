# Filedrop Client Architecture

## Role

The standalone Electron app discovers FileDrop servers on the local network, displays their name, ID, IP address, and port, checks the chosen server, then opens its HTTP interface in the system browser. It is a discovery launcher, not a file browser, download manager, torrent client, or server admin console.

## Code layout

- `src/main.js`: Electron main process, Bonjour discovery, server map, health check, external browser launch, and window lifecycle.
- `src/preload.js`: narrow contextBridge IPC API.
- `src/index.html`: renderer markup and Content Security Policy.
- `src/renderer.js`: scan controls, discovered-server list, selection, connection feedback.
- `src/style.css`: UI styling and responsive layout.
- `src/assets/`: icon, logo, favicon.

## Discovery

The main process browses Bonjour service type `filedrop` over TCP (`_filedrop._tcp.local.`). It extracts a valid IP, service port, display name, and ID from the DNS-SD record/TXT properties. IPv4 is preferred when available. Servers are keyed by ID, sorted by display name, and list updates are sent to the renderer. Service-down events remove the entry; discovery errors are forwarded to the UI.

## Connect behavior

Connect looks up the selected server in the current discovery map and performs an HTTP GET to `/healthz` with a 2.5 second timeout. It accepts only HTTP 200 with a trimmed body of `ok`. On success it opens `http://<address>:<port>/` through Electron's `shell.openExternal`. The client therefore currently expects an HTTP server and browser UI, not a BitTorrent peer endpoint.

## Electron security

The BrowserWindow enables context isolation and sandboxing, with Node integration disabled. The preload exposes only scan, connect, and discovery/error event methods. Renderer navigation and new windows are blocked; external links are opened by the main process. Discovery itself is not authentication, so users should only connect to recognized servers.

## Packaging and CI

- Windows: NSIS installer (`npm run dist:win`).
- macOS: DMG (`npm run dist:mac`).
- Linux: AppImage (`npm run dist:linux`).

GitHub Actions builds each package on a native OS runner, installs via `npm ci`, and uploads build artifacts for 14 days. `electron-builder` publishing is disabled in the package scripts (`--publish never`), so ordinary CI builds do not need a GitHub PAT or publish a release. Packages are unsigned development builds; macOS signing and notarization are not configured. Node.js 22.12+ is the documented development baseline.

## Limitations and next validation

- Android is a separate future client; Electron does not package for Android.
- mDNS discovery can be blocked by guest Wi-Fi, VLANs, client isolation, VPNs, or firewalls.
- `/healthz` is availability-only, not capability negotiation or authentication.
- Verify TXT metadata and health response compatibility with both server implementations through end-to-end tests.
- A successful all-platform workflow run is needed before claiming CI packaging is verified.

## Shared protocol specification

The same compatibility contract is maintained in [protocol.md](protocol.md). It documents both server implementations and distinguishes source-level compatibility from end-to-end testing.
