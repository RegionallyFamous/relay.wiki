# OpenStation integration

Relay is an actual App Framework app, not an iframe dressed as a native window.

## Registration

`relay.php` appends its `apps` directory through `openstation_apps_directories`. OpenStation discovers `apps/relay/relay.os.php`, which returns `OpenStation\App::define('relay')`.

The app declares:

- Relay title, envelope icon, 880×680 initial size, 320×360 minimum, and dock placement.
- `manage_options` capability gate. Network-admin and user-admin requests are excluded; individual multisite sites remain supported.
- State schema: `folder`, `query`, `severity`.
- `archive`, `snooze`, `restore`, and `visit` actions.
- A shared-runtime Refresh title-bar button, plus refresh on focus and restore.
- Data computed from the acting administrator's current-site records and an active-count badge effect.

The collector still runs on ordinary WordPress admin pages, including admin pages inside OpenStation. No background crawl impersonates a user or executes plugin admin callbacks off-screen.

## Client and components

`relay-client.js` registers via the documented `openStationAppsPending` queue. It receives `defineApp`, `html`, and `formatDate` from the shared runtime. OpenStation loads it using `App::client()` and loads the app stylesheet through `App::style()`.

Folder selection, search, and notice-type filtering run locally over already-fetched records. Persistence goes through framework dispatch. The view uses `<os-button>`, `<os-text-field>`, `<os-select>`, `<os-option>`, and `<os-badge>`. Escaping comes from the framework's `html` tag, and styling reads the shared `--os-ui-*` and `--os-app-tone` tokens.

The source-page action accepts only a stored notice id. The server looks up its sanitized admin URL and calls `$os->open_url()`; a caller cannot supply an arbitrary destination.

## Shared behavior

Both the native app and regular WordPress inbox call the same mutation method, including capability checks, id validation, write locking, and save confirmation. User choices therefore agree across both surfaces after refresh. A continuously open native window does not yet receive live collection broadcasts; use Refresh or refocus the window.

OpenStation's regular Relay admin-menu shortcut may still open the fallback admin view, while the native Relay dock tile opens the app. General URL remapping is a follow-up navigation improvement.

## Framework reference

Verified against the official `WordPress/openstation` source at commit `a48d37b8bfdc6453056eb9345ff610c396a71e15` (plugin version 1.1.6). The App Framework remains experimental upstream.

- [App Framework documentation](https://github.com/WordPress/openstation/blob/a48d37b8bfdc6453056eb9345ff610c396a71e15/docs/app-framework.md)
- [WordPress framework host](https://github.com/WordPress/openstation/blob/a48d37b8bfdc6453056eb9345ff610c396a71e15/includes/framework/wordpress.php)
