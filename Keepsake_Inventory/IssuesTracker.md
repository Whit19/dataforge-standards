# Keepsake Inventory — Issues Tracker

**Last updated:** 2026-12-18

## Open

### KII-005 — Refusal of an unapproved account not yet proven in the real app
**Status:** Open (logged 2026-11-30)
**Description:** Access for an approved person is proven by a real upload and save as the admin. The opposite case — a signed-in person with no `users/{uid}` document — has only been checked with the Rules Playground, which cannot simulate the Storage rules' Firestore lookup.
**Resolution:** None yet. Create a second test account with no `users` document; expect "Waiting for approval", no data, and permission errors in the browser console for any read.

### KII-006 — npm audit reports high-severity findings through Firebase
**Status:** Open (logged 2026-11-30)
**Description:** `npm audit` lists 8 findings (4 moderate, 4 high). The high ones come from `@grpc/grpc-js` via `firebase`; they were present from the first install, before jszip was added. The browser build is believed not to use gRPC, but this is unconfirmed.
**Resolution:** None yet. Never run `npm audit fix --force` (it would downgrade Firebase to a much older major version).

### KII-007 — Main bundle is large
**Status:** Open (logged 2026-11-30)
**Description:** The main JavaScript chunk is about 992 KB (297 KB gzipped), mostly the Firebase SDK; Vite warns about chunk size. jszip is already split into its own lazily loaded chunk (about 96 KB).
**Resolution:** Deferred until more screens exist; then split screens with dynamic imports.

### KII-008 — Firebase emails often land in spam
**Status:** Open (minor) (logged 2026-11-30)
**Description:** Password-reset emails use Firebase's default template and sender, and often land in spam.
**Resolution:** None yet. The template wording can be customized in the Firebase console (Authentication → Templates). Tell family members to check spam.

### KII-009 — Item viewer cannot show who added or last changed an item
**Status:** Open (minor) (logged 2026-11-30)
**Description:** The mockup showed "added by / changed by" names. Items store only user ids, and only an admin can read the `users` collection, so editors cannot turn an id into a name.
**Resolution:** None yet. Possible fix: store the person's display name on the item at save time.

### KII-010 — Icon files still use the earlier rose colour
**Status:** Open (minor) (logged 2026-11-30)
**Description:** The shipped icons (and the icon source file) use `#c4505a`; the app accent is now `#b2434e` (KI-020).
**Resolution:** None yet. Re-export the 180, 192 and 512 px icons in the new colour, white background.

### KII-011 — Touch behavior tuned by feel on the phone
**Status:** Open (minor) (logged 2026-11-30)
**Description:** Pinch-zoom, drag, double-tap and the 36 px Edit button cannot be tested off the phone. The zoom maths was tested; the gestures were not.
**Resolution:** Try on the installed app and tune from what is seen (too fast, jumpy, Edit hit by accident).

### KII-012 — Item form shows a general save error
**Status:** Open (minor) (logged 2026-11-30)
**Description:** When a save fails, the form always shows "Could not save. Check your connection and try again." The more specific photo messages ("A photo could not be uploaded…", "That file is not a picture.") exist but never reach the screen, against the prototype lesson to show the real error.
**Resolution:** None yet. Show the thrown error's message when it is one of the app's own strings.

### KII-013 — Storage rules allow any folder name under an item
**Status:** Open (minor) (logged 2026-11-30)
**Description:** The rule matches `items/{itemId}/{kind}/{fileName}` for any `kind`, broader than the two folders used (`photos`, `measure`). Access still requires an active approved person, an image, and under 10 MB.
**Resolution:** Optional tightening to the two folder names; not done.

## Deferred

### KII-001 — Prototype storage unreliable: saved items not loading, "Save failed" on add and edit
**Status:** Deferred (logged 2026-11-26)
**Description:** Saving worked in some views of the published artifact and failed in others; the same artifact sometimes showed no saved items. Cause not confirmed from inside the artifact.
**Resolution:** Not being fixed — superseded by the Firebase rebuild (KI-002).

### KII-004 — A web app cannot launch Apple's Measure app or read its result back
**Status:** Deferred (logged 2026-11-26) — platform limitation
**Description:** There is no hook between a web page and the Measure app.
**Resolution:** Workaround in use (KI-007): take the measured photo in Measure, then add it from the photo library under Measured pictures.

## Resolved

### KII-002 — Prototype data may exist only inside the Claude artifact's storage
**Status:** Resolved 2026-12-18 (logged 2026-11-26)
**Description:** Items entered while testing the prototype live in Claude artifact storage, which behaved inconsistently: in some views the list came up empty with "Could not load saved items," and saves failed in others. Nothing has been confirmed lost, but nothing is backed up.
**Resolution:** Closed by Tom on 2026-12-18: the prototype's export was run on 2026-11-26 and contains 0 items. Tom confirmed the prototype held only test entries, so there is nothing to rescue or import (KI-024).

### KII-003 — The prototype uses `confirm()` and `prompt()`, which a standalone iOS PWA blocks
**Status:** Resolved 2026-11-30 (logged 2026-11-26)
**Description:** Delete-item, remove-category and duplicate-category used browser dialogs, which are blocked in an installed PWA (Master Protocol Section 9).
**Resolution:** The rebuild uses inline confirmations on the page for delete, remove and rename. A search of the app's `src/` finds no `confirm(`, `prompt(` or `alert(`.
