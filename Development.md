# Development

Clone `https://github.com/RegionallyFamous/relay.git`. Use PHP 7.4+ for syntax/model checks and Node 22 for the development tools. The plugin itself has no npm runtime dependencies.

```sh
npm ci
php tests/merge.php
php -l relay.php
php -l apps/relay/relay.os.php
node --check assets/inbox.js
node --check apps/relay/relay-client.js
python3 scripts/package.py
```

The package script produces `dist/relay-0.2.0.zip` and a self-contained `dist/blueprint.json` for WordPress Playground. Only the plugin entry, uninstall handler, assets, app files, license, and user documentation enter the install ZIP. Tests, fixture code, screenshots, package manifests, and dependencies do not.

## Real WordPress integration tests

```sh
npm run test:integration
RELAY_WP=6.4 RELAY_PHP=7.4 npm run test:integration
RELAY_WP=latest RELAY_PHP=8.4 npm run test:integration
OPENSTATION_PATH=/absolute/path/to/openstation npm run test:integration
RELAY_MULTISITE=1 OPENSTATION_PATH=/absolute/path/to/openstation npm run test:integration
```

These create disposable WordPress installations, use actual WordPress APIs, and write machine-readable reports under `tests/evidence/`. Never load `tests/integration.php` into a production site: it creates test users and, in multisite, a test site.

## Browser tests

Start the standard demo:

```sh
npx wp-playground server --wp=6.8 --php=8.3 --port=9427 \
  --mount="$PWD:/wordpress/wp-content/plugins/relay" \
  --blueprint="$PWD/tests/blueprint.json"
npm test
```

The native browser suite expects a disposable OpenStation site on port 9428. Activate both plugins, enable OpenStation for the demo administrator (`desktop_mode_mode` user meta equals `'1'`), and use the same notice fixtures. Mount an OpenStation checkout with its built assets. `npm run test:native` tests that site; `RELAY_NATIVE_URL` overrides its admin URL. A modern OpenStation checkout is required; a historical version with the same plugin version string may not contain the experimental App Framework.

On macOS browser tests use installed Google Chrome by default. Set `CHROME_PATH` for another executable; browser test helpers also support Playwright's bundled Chromium when that variable is omitted outside macOS.

`npm run test:extended` exercises the standard inbox's security responses, failed requests, keyboard use, accessibility, mobile widths, large batches, and concurrent collection. Both browser suites use synthetic notices, never a production site's data.

## Compatibility

OpenStation's supported third-party client API avoids a Vite alias, framework fork, or copied UI library. Native app code lives in `apps/relay/`. WordPress's ordinary inbox remains in `assets/inbox.js`; both routes use `Station_Inbox::change()` and the same data.

The historical `station_inbox_*` AJAX and metadata names remain stable to preserve data from the first preview. The public product, app id, plugin folder, and text domain are Relay.

For an automatically started and stopped test site, run `node scripts/test-browser.mjs`. To run the native suite the same way, use `OPENSTATION_PATH=/absolute/path/to/openstation node scripts/test-browser.mjs --native`. Ports 9427 and 9428 must be free respectively.
