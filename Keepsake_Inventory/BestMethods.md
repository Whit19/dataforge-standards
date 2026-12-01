# Keepsake Inventory — Best Methods

**Last updated:** 2026-11-30

Hard-won lessons for this project. Read before writing any code.

## Prototype lessons (carry into the rebuild)
- **A Claude artifact's built-in storage is not a production datastore.** Saving needs a Claude account for every viewer, there is no real login, and storage behaved inconsistently between views. Keep real data in Firebase; use an artifact only to prototype a layout.
- **Always give the person an export before trusting a store.** The Export data (.json) button was added so entered data could survive a platform change.
- **Show the real error.** A generic "Save failed — try again" hid the cause. Surface the actual error message and the record size. (Not yet met in the rebuild — KII-012.)

## Design
- **Review mockups on the phone before coding.** It caught real problems early: large photos in the list meant endless scrolling, so a compact view became the default; the Edit button was too easy to hit.

## Mobile UI
- **Do not rely on the Enter key to submit on a phone.** Give every add-field a visible Add button; keep Enter as a bonus.
- **Accept comma-separated input** where a person adds several things at once (sub-categories, categories); skip duplicates.
- **Do not make the whole card tappable if it contains a swipeable gallery.** Tap and swipe conflict; use an explicit Edit button.
- **Toggles that mean yes/no should look like checkboxes** (box plus checkmark). Reserve colored dots for values that carry meaning elsewhere, such as the decision status.
- **Node renders prove layout, not touch.** Rendering screens with sample data catches wrong text and missing parts, but pinch-zoom, double-tap, drag and file pickers must be tried on the actual phone before calling them done.

## Photos
- **Do not store photos as base64 inside Firestore documents.** Documents cap at about 1 MiB. Store files in Firebase Storage and keep the path in the record.
- **Resize on the device before upload,** long edge about 1600 px, JPEG quality about 0.82 — small enough to upload on weak signal, large enough to read a hallmark when zoomed.
- **One file input without `capture`** lets iPhone offer both Take Photo and Photo Library; one input serves both the photo and measured-picture groups. (This replaces the prototype's two-input approach.)
- **Upload photos before writing the record, and clean up on failure.** Generate the document id first, upload, write, and only then delete removed files — nothing is left half-saved.
- **Photo download URLs contain access tokens.** Keep them out of exports, logs and docs; store the Storage path and regenerate links when needed.
- **Browser reads of Storage files need bucket CORS.** Downloading photos inside the web app (for a backup) fails until a CORS configuration is applied to the bucket.

## Firebase
- **A Firestore `orderBy` silently drops documents missing that field.** Always set the sort field (`updatedAt`) on every write.
- **Field names are case-sensitive.** A `displayname` field is not `displayName`; the app falls back to the email and nothing errors.
- **If sign-in works but Firestore cannot read the approval document, check `VITE_FIREBASE_PROJECT_ID` in `.env.local` first.** A one-character typo there sends Firestore to a non-existent project while Auth (which uses the API key and auth domain) still works. Check values with true/false comparisons; never print them.
- **A missing document that came from the local cache is not proof it is missing.** Treat it as "can't check" until the server answers (AuthContext).
- **Admin-created users:** a web app cannot create or look up Firebase Auth accounts, so the admin adds them in the console and pastes the UID into the app, unless a Cloud Function is added.
- **Rules Playground:** the location box is prefilled with the path prefix, so enter only `items/test`. The Storage playground cannot simulate the cross-service (Firestore lookup) case, so prove that side with a real upload in the app.

## iPhone PWA and hosting
- `window.confirm()` and `prompt()` are blocked in a standalone iOS PWA. Use inline UI (Master Protocol Section 9).
- **After deploying, close the installed app fully and reopen it once or twice** to get the new version (service worker).

## Process and tooling
- **dataforge-standards is public.** No personal names, locations, values or dollar figures in any doc (Sections 5c and 6a). Anything family-specific is data in Firestore, not text in a doc.
- **Do not edit the prototype further.** New behavior goes in the rebuild; fixes to the artifact only matter if they protect data (export).
- **Tell Claude Code explicitly: commit to `main`, no branch, stage only that prompt's file, then push.** It once created a branch on its own.
- **Run a prompt's dependency first.** A build failed because `vite.config.js` referenced `sw.js` before it existed. When one prompt breaks the build until the next, do both, commit them separately and push once, so `main` never holds a failing build.
- **PowerShell:** quote comma-separated deploy targets (`firebase deploy --only "firestore:rules,storage"`); no `&&` chaining.
- **npm 12 blocks install scripts:** a global `claude-code` install needs `npm install -g --allow-scripts=<pkg> <pkg>`. In this repo the blocked Firebase postinstall scripts are not needed for the build.
- **Never run `npm audit fix --force`** — it would downgrade Firebase (KII-006).
- **Notion:** the claude.ai Notion connector in chat points at the personal workspace; the DataForge workspace is reached only from Claude Code through the `notion-dataforge` MCP server. The Projects database has no Stack or Docs-path properties; those details live in the Description line.
