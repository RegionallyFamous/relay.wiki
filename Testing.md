# Testing

Validation for Relay 0.2.0, September 5, 2026. All installations used here are disposable, with synthetic notice fixtures.

## Executed checks

| Environment | Result |
|---|---|
| WordPress 6.4.10 / PHP 7.4.33, standalone | 27 integration checks passed |
| WordPress 7.1 / PHP 8.4.23, standalone | 27 integration checks passed |
| WordPress 6.8.8 / PHP 8.3.32 / OpenStation 1.1.6, multisite | 36 integration checks passed |
| WordPress 6.8.8 / PHP 8.3.32 / OpenStation 1.1.6, single site | Native registration, data/action dispatch and browser interactions passed |
| Standard WordPress browser suite | Collection, recurring notices, archive/restore/snooze, search, warning/error/form/save-message visibility, failed saves, nonce rejection and reflow passed |
| Extended browser suite | Malformed payloads, unsafe markup/URLs, concurrent saves, anonymous denial, keyboard folder navigation, 150-record retention, HTTP failure, no-JS behavior, and 320/390/768/1440px widths passed |
| Native OpenStation browser suite | Real window mount, search and type filtering with no requests, archive/restore/snooze dispatch, local folders, desktop/mobile reflow, and no uncaught JS errors passed |
| Accessibility | Axe WCAG 2 A/AA and 2.1 AA scan: no detected violations within either Relay view |
| Package | Native app files included; tests and npm dependencies excluded; self-contained Playground blueprint boots |
| Dependencies | `npm audit`: zero reported vulnerabilities after updating the test tool's transitive `qs` dependency |

Automated accessibility checks are scoped to Relay, not the entire WordPress or OpenStation shell. They do not replace screen-reader testing. Native mobile checks used a 390px viewport. Browser tests used Chrome; Firefox, WebKit and real mobile hardware remain untested.

## What the integration suite covers

Actual WordPress user metadata, current-user capability checks, input types, batch size, same-site URL reconstruction, archive persistence, 24-hour snooze and expiry, missing ids, duplicate notices, malformed records, markup stripping, overlapping and stale locks, database-write failures, lock release, separate administrators, subscribers, anonymous users, per-site isolation, and uninstall preserving unrelated metadata.

The native tests load the real OpenStation registry and runtime, not stubs. They check app discovery, companion-asset resolution, shared inbox data, mutation dispatch, trusted source lookup, and unauthorized-user denial.

The concurrent browser test accepts success or an explicit retryable conflict. Every successful write must remain in the subsequent record set; silently losing a successful write fails the test.

## Findings fixed during testing

- A four-worker test exposed lost successful writes. Both UI routes now use an atomic shared write lease; the original `add_option()` lease was rejected because WordPress uses an upsert.
- A multisite environment check incorrectly hid the native app on ordinary sites: it now checks the actual network-admin screen.
- The native view used the wrong foreground token on dark themes: it now inherits OpenStation's palette.
- Secondary text in the WordPress view measured 4.43:1: it was darkened to meet the scan's required contrast.
- Malformed action/id payloads now return validation errors instead of reaching string processing.

## Evidence and reproduction

[Raw test evidence](https://github.com/RegionallyFamous/relay/tree/main/tests/evidence) includes JSON integration reports, accessibility results, concurrent request statuses, and native/fallback screenshots. See [Development](Development) for commands. The repository's GitHub Actions workflow runs the WordPress version matrix and standalone browser suite on pushes and pull requests. Native OpenStation checks are run locally against a built checkout; they are not yet part of hosted CI.

## Remaining coverage

Real third-party plugin compatibility, network-admin UI behavior, Redis/Memcached-backed object caches, a killed process during an actual database write, screen-reader workflows, focus after every list mutation, translated admin locales, and Firefox/WebKit/mobile devices. Keep the release marked as a preview until the compatibility work is done.

## Hosted CI result

[Relay checks — all four jobs passed](https://github.com/RegionallyFamous/relay/actions/runs/33977302940) on commit `a1057b05b99fa4e32293545d4e8de61bb82bfcb5`: the three WordPress/PHP combinations plus the Linux Chromium browser/package/audit job. This includes the final atomic-lock implementation.
