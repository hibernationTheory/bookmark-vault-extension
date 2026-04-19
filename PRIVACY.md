# Privacy Policy — Bookmark Vault

_Last updated: April 17, 2026_

Bookmark Vault is a Chrome extension that helps you rediscover, explore, and organize your own bookmarks. Your privacy matters, so this policy is short and specific.

## What data the extension accesses

Bookmark Vault reads your Chrome bookmarks (titles, URLs, folders, and the dates you saved them). This access is required for the extension's core features — indexing, search, categorization, timeline, duplicates, and rediscovery.

## Where that data goes

**Nowhere.** All processing happens locally, inside your browser. The extension uses `chrome.storage.local` to cache the categorized index on your own machine. No bookmarks, URLs, titles, or any derived data are transmitted to Bookmark Vault's developer or to any external server.

- No analytics, telemetry, or tracking.
- No third-party SDKs.
- No user accounts, no cloud sync, no data sharing.
- No advertising.

## Third-party requests

To display site icons next to each bookmark, the extension loads favicon images from Google's public favicon service (`https://www.google.com/s2/favicons`). This request includes the domain of the bookmark (for example, `github.com`), so Google can see which domains you are viewing inside the extension. This is the same mechanism Chrome itself uses for favicons. No URLs, titles, or other bookmark data are sent — only the domain needed to fetch the icon.

If you would like to avoid this, you can block the service at the network level; the extension will continue to function without favicons.

## Permissions and why they're used

- **`bookmarks`** — read and delete your Chrome bookmarks (core feature).
- **`storage`** — store the local, categorized index of your bookmarks.
- **`sidePanel`** — render the extension's UI in Chrome's side panel.
- **New tab override** — replace the default new tab page with a rediscovery grid.

## Data retention and deletion

The local index lives in `chrome.storage.local` and is rebuilt automatically whenever your bookmarks change. Uninstalling the extension removes all of its stored data from your browser.

## Changes to this policy

If this policy changes, the "Last updated" date above will change with it. Because the extension stores nothing off-device, policy updates cannot affect any data that was previously collected — because none was.

## Contact

Questions or concerns: hi@heuristi.ca
