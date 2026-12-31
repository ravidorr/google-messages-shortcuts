# Chrome Web Store Listing — Messages Shortcut Actions

> Last Updated: 2026-10-10

Internal listing metadata for the Chrome Web Store Developer Dashboard. Do not include this file in the packaged extension ZIP.

## Store Listing

**Extension Name**

Messages Shortcut Actions

**Short Description**

Keyboard shortcuts and row actions for Google Messages Web: archive, trash, read/unread, and more.

**Detailed Description**

Messages Shortcut Actions adds keyboard shortcuts, on-row action pills, and list navigation to Google Messages Web in Chrome.

Use default shortcuts to archive, move to trash, mark conversations read or unread, and optional shortcuts to open Archived, start a chat, or open Spam and blocked. Mute, unmute, block or report spam, copy message, and share on WhatsApp appear as pills on conversation rows when you hover or focus a row. A compact popup controls trash confirmation, whether conversations open on hover, pill visibility, pause, and reset preferences.

Open the full shortcut guide from the popup for defaults, page-local navigation keys, and limitations. The extension runs only on Google Messages Web. It sends nothing in the background; the Share on WhatsApp pill opens WhatsApp with the latest message preview text only when you click it.

**Category**

Social & Communication

**Single Purpose**

Provide keyboard shortcuts and conversation-row actions for Google Messages Web.

**Primary Language**

English

## Graphics & Assets

| Asset | Dimensions | Status | Filename |
| --- | --- | --- | --- |
| Store Icon | 128×128 PNG | Ready | `icons/icon128.png` |
| Screenshot 1 | 1280×800 or 640×400 | Needs update | (capture from Google Messages with pills/shortcuts) |
| Screenshot 2 | 1280×800 or 640×400 | Not created | |
| Screenshot 3 | 1280×800 or 640×400 | Not created | |
| Small Promo Tile | 440×280 | Not created | |
| Marquee Promo Tile | 1400×560 | Not created | |

### Screenshot Notes

- Show Google Messages conversation list with shortcut pills visible on hover or focus.
- Show the extension popup with preferences and the link to the user guide.
- Optional: command palette or in-page shortcut help (`Shift+/`) on Google Messages.

## Permissions Justification

| Permission / access | Type | Justification |
| --- | --- | --- |
| `storage` | permissions | Saves your popup choices on this device only: trash auto-confirm, open on hover, pill visibility, and pause. Nothing is synced or sent to a server. |
| `tabs` | permissions | Finds the active Google Messages Web tab so keyboard shortcuts from Chrome reach the correct tab and the background worker can route commands safely. |
| `https://messages.google.com/web/*` | content_scripts (matches) | Runs only on Google Messages Web to add shortcuts, pills, navigation, and the popup-linked behavior on pages you already use. No other sites are injected. |

## Privacy & Data Use

### Data Collection

**Does the extension collect user data?** No

The extension does not collect, store on a server, or transmit conversation content, contacts, or usage analytics in the background. The one user-initiated exception is the Share on WhatsApp pill, which opens `https://wa.me/?text=…` with the latest message preview text when you click it. Local preference keys live in `chrome.storage.local` on the device. See [PRIVACY.md](PRIVACY.md).

| Data Type | Collected? | Transmitted Off-Device? | Purpose | Shared with Third Parties? |
| --- | --- | --- | --- | --- |
| Personally identifiable info | No | No | — | No |
| Health info | No | No | — | No |
| Financial info | No | No | — | No |
| Authentication info | No | No | — | No |
| Personal communications | No | Only when you click Share on WhatsApp | Prefills the message preview text in a `wa.me` link | Only WhatsApp, and only on your click |
| Location | No | No | — | No |
| Web history | No | No | — | No |
| User activity | No | No | — | No |
| Website content | No | No | — | No |

### Data Use Certification

- [x] Data is NOT sold to third parties
- [x] Data is NOT used for purposes unrelated to the extension's core functionality
- [x] Data is NOT used for creditworthiness or lending purposes

## Privacy Policy

**Privacy Policy URL**

https://github.com/ravidorr/google-messages-shortcuts/blob/main/PRIVACY.md

## Distribution

**Visibility:** Public

**Regions:** All regions

## Developer Info

**Publisher Name**

ravidorr

**Contact Email**

raanan@avidor.org

**Support URL / Email**

https://github.com/ravidorr/google-messages-shortcuts/issues and [SUPPORT.md](SUPPORT.md)

**Homepage URL**

https://github.com/ravidorr/google-messages-shortcuts

**Public listing**

https://chromewebstore.google.com/detail/messages-shortcut-actions/dhdkppijmdfhgmbedgimkgenbmfhldjn

## Version History

Each merge to `main` triggers the Publish Chrome Web Store workflow, which submits the version in `manifest.json` unless the store already publishes that version. A newer merge cancels any submission still pending review, so not every merged version is reviewed or published. The Chrome Web Store developer dashboard is the source of truth for review and publication status; this table lists recent versions only (see [CHANGELOG.md](CHANGELOG.md) for the full history).

| Version | Date | Changes |
| --- | --- | --- |
| 1.16.4 | 2026-12-31 | Dependency security update only; no extension behavior, permission, or store copy changes |
| 1.16.3 | 2026-12-09 | Fix conversation shortcut pills rendering off-screen; no permission or store copy changes |
| 1.16.2 | 2026-12-08 | Dependency security update only; no extension behavior, permission, or store copy changes |
| 1.16.1 | 2026-12-04 | Dependency security updates only; no extension behavior, permission, or store copy changes |
| 1.16.0 | 2026-11-22 | Copy message and Share on WhatsApp pills on conversations with a message preview; privacy and store disclosures updated for the user-initiated wa.me share |
| 1.15.2 | 2026-10-30 | Pin patched re2js and stop dev-dependency-only changes from requiring a release; no user-facing changes |
| 1.15.1 | 2026-10-26 | Development dependency updates; no user-facing changes |
| 1.15.0 | 2026-10-26 | Copy one-time code pill on conversations with a detected verification code |
| 1.14.25 | 2026-10-10 | Icon-only action pills with shortcut reveal on hover or focus |
| 1.14.24 | 2026-10-10 | GitHub Pages guide deploy fixes; popup points to hosted user guide |
| 1.14.23 | 2026-10-10 | Compact popup; GitHub Pages user guide |
| 1.14.22 | 2026-10-10 | Override vulnerable Markdown lint transitive dependencies |
| 1.14.21 | 2026-10-10 | Built-in mark-as-read live validation API on Google Messages Web |
| 1.14.20 | 2026-10-09 | Repository baseline: quality tooling, release gating, CI, hooks, design-system docs |

## Review Notes

### Known Issues / Limitations

- Depends on Google Messages Web DOM; UI changes can break automation until updated.
- Chrome allows four extension keyboard shortcuts; mute, unmute, and block or report spam use row pills.
- Mark-as-read live validation is contributor-only (storage opt-in), not a user-facing feature.

### Rejection History

None recorded.
