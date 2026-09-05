# Architecture and privacy

## Notice collection

The collector reads ordinary top-level notices beneath `#wpbody-content`, including its immediate `.wrap`. It excludes Relay itself, `#message`, and notices containing forms or input controls. It extracts text, discards scripts/styles/dismiss controls, and posts at most 40 records in a request protected by a WordPress nonce and `manage_options`.

Only informational notices with no custom button are hidden, and only after the server confirms that the matching text is stored. Errors, warnings, successes, forms, and custom buttons remain visible. A failed network request, expired nonce, conflict, or failed database write leaves the original notice visible.

This is intentionally conservative. It does not promise to capture arbitrary nested banners, editor toasts, or notices added after the initial scan. Plugin-provided severity classes can be inaccurate. Identical text and severity from two plugins are currently one record; changing text is a new record. Sender provenance is not yet established.

## Storage and scope

Records live in user metadata under `station_inbox_<blog_id>`. Reads always use the acting user's id; neither the AJAX route nor app actions accept a target user id. Each record contains an SHA-256 identity of normalized text and severity, text, severity, source admin URL, first/last seen times, archive state, and snooze deadline.

At most 150 records are retained, ordered by most recent encounter. Eviction also removes the remembered archive decision for that record; it can return as new if emitted again. Snoozes become active again by time comparison on the next load/refresh, with no scheduled job or email.

Source URLs are reconstructed under the site's admin URL, keeping only an allowed PHP path and a plugin-page query parameter where applicable. Original nonces and action parameters are discarded. Notice markup and original action buttons are not persisted as executable UI.

Data is stored in the WordPress database and is not encrypted separately from that database. Other trusted server-side plugins, database administrators, and backups can access it. “Private inbox” describes application-level access between users, not secrecy from the site owner or server.

## Simultaneous writes

An atomic `INSERT IGNORE` into a unique, non-autoloaded option name per user in the current site’s options table acts as a short write lease. The lease has an expiry and a random ownership token. `add_option()` is deliberately not used: its upsert can replace an existing lock during a race. Collection and user actions share it, including the first save to an empty inbox. A competing request gets a retryable HTTP 409 instead of overwriting data. User metadata is reread after acquiring the lease. `finally` releases the lease; a stale lease can be recovered after 60 seconds.

## Deletion

Deactivation preserves records. The uninstall handler removes Relay's prefixed inbox metadata for all users and sites. Fixture data, npm dependencies, and test scripts are never included in the install ZIP.

## Known boundaries

English-only UI, no source adapters, no background collection, no background broadcasts, no unread/read state, no bulk actions, and no automatic promotion classification. Network-admin screens are not collected. Native and fallback views share data but do not live-sync continuously.
