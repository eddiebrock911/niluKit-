# Security and Privacy Review

## Summary

Client-side privacy and injection fixes were applied to niluKit. JavaScript syntax checks pass.

| Severity | Status | Area |
|---|---|---|
| High | Fixed | Hardcoded application password removed |
| High | Fixed | Chat PIN now stored as a SHA-256 hash |
| High | Fixed | Message menu actions use DOM event handlers |
| High | Fixed | Media and GIF URLs are validated before use |
| High | Fixed | Typing names use `textContent` instead of HTML |
| High | Fixed | Deleted-message archive and browser archive helper removed |
| High | Fixed | Klipy API key removed from client code |
| High | Fixed | Approximate location requires confirmation and is rounded |
| Medium | Fixed | Uploaded images are re-encoded to remove metadata |
| Medium | Fixed | Google Analytics removed |
| Medium | Fixed | Translation request removed |
| Medium | Fixed | Notifications no longer expose message text |
| Medium | Fixed | Stable local device ID removed |
| Medium | Fixed | Voice cancellation prevents upload |
| Low | Fixed | Service worker now caches `live-chats.js` |

## Remaining server-side requirement

The Firebase configuration is still client-visible. Firebase Authentication, UID-based authorization, and Firebase Realtime Database rules must be configured in Firebase Console. Client-only checks cannot prevent direct database access.

Recommended rules should:

- Require authentication for reads and writes.
- Restrict users to the intended identities or roles.
- Prevent impersonation through a sender or name field.
- Limit message size and media fields.
- Prevent users from modifying pins, reactions, presence, and deleted state outside authorized operations.
- Add server-side deletion and retention logic.

## Verification

Verified with:

- `node --check script.js`
- `node --check live-chats.js`
- `node --check notifications.js`
- `node --check service-worker.js`
