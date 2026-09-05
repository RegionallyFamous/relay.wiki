# Feature roadmap

These are proposals, prioritized from the current behavior and testing. They are not implemented unless explicitly marked shipped.

## Shipped in 0.2.0

Native OpenStation app, local folder/search/type filters, shared archive/snooze/restore actions, source-page opening through the framework, native dock count, and safer simultaneous writes.

## Next: daily-use improvements

| Priority | Feature | User benefit | Acceptance criteria |
|---|---|---|---|
| 1 | Bulk archive with Undo | Clear a batch of routine notices without repeated clicks | Select visible notices, archive one atomic batch, show an Undo action, preserve unrelated records and warning visibility. |
| 2 | Flexible snooze | “Later” matches the user's working day | Choices for one hour, tomorrow, next week, and a specific local date; show the return time in both views; test time zones and daylight-saving changes. |
| 3 | Live inbox refresh | New notices reach an already-open Relay window | Publish a scoped OpenStation content-change signal after successful collection; refresh visible windows and badges; avoid loops, polling storms, and broadcasts of notice text. |
| 4 | One Relay destination | Admin menu, dock, and shortcuts open the same app | Use the supported native URL remap API; preserve a working fallback when OpenStation or its App Framework is unavailable. |

## Next: trustworthy collection

| Priority | Feature | User benefit | Acceptance criteria |
|---|---|---|---|
| 5 | Late-arriving notices | Catch notices added after the page loads | Narrow MutationObserver scope, debounce batches, deduplicate rescans, observe text changes, never capture editor UI, and leave notices visible on save failure. |
| 6 | Verified sender labels and rules | “Quiet this plugin's promotions” becomes possible | Prefer an explicit publisher API or tested adapters over guessed CSS ownership. Show unknown sources honestly. Any hide rule is opt-in and has a visible preview and reset. |
| 7 | Keep / pin and retention controls | Useful instructions are not displaced by a noisy plugin | Pinned notices survive ordinary eviction; cap storage explicitly; provide per-user delete history and explain what deletion forgets. |
| 8 | Read / unread | The badge means “new to me,” not just “not archived” | Separate read state from archive state; define when a notice becomes read; never auto-mark the whole inbox read just because its window gets focus. |

## Before a stable release

Test a real compatibility set (WooCommerce, a backup plugin, an SEO plugin, a form plugin, and an updater); add translation support; check keyboard focus after every mutation; verify uninstall on single and multisite installs; test nondefault admin paths and common object caches; and run more browsers. Synthetic fixtures prove mechanics, not compatibility with every plugin.

## Keep Mio useful

Use Mio for the caught-up state and concise summaries such as “Two notices need attention.” Avoid mascot popups that create another interruption. A digest should be in-app first; any email delivery would require an explicit opt-in and separate privacy review.

## Suggested next build

Start with **bulk archive + Undo**, then **flexible snooze**, then **live refresh and unified navigation**. These improve the core inbox without depending on unreliable sender detection. Broader suppression should follow provenance work, not precede it.
