# ICTON Preferans Training — Beta 1.2 (PWA)

This update adds a manifest, three PNG icons and a service worker to the
tested Beta 1.1 HTML. The game JavaScript is unchanged. The existing
Beta 1.1 engine.wasm and wasm_exec.js are required and are NOT included.

## Installation

Copy all files from the site directory into the existing Preferans-Training
publication folder (keep engine.wasm, wasm_exec.js and .nojekyll).
The relative URLs work under the GitHub Pages repository path.

Serve over HTTPS, or localhost for local testing. On the first online visit,
wait for the Offline ready message before switching off the network.
Install from the in-game Install app button when available, or the browser menu.
Fullscreen is requested; standalone mode is the fallback.

## Update policy

For EVERY future release, change VERSION in sw.js before publishing changes
to index.html, engine.wasm, wasm_exec.js, icons or the manifest.
The new worker precaches the whole release. It waits until all old game
windows are closed before activating, so an active game is not interrupted.
No game/session persistence has been added.

## Validation

JavaScript syntax and simulated service-worker install, activation, offline
asset retrieval, URL scope and install prompt behavior passed. A real browser
installation and offline gameplay must still be checked locally or on GitHub Pages.
