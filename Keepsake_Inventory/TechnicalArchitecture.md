# Keepsake Inventory — Technical Architecture

**Last updated:** 2026-11-30 (built and deployed)

## Stack
- Frontend: React + Vite, plain JavaScript; PWA installed on iPhone (Safari → Share → Add to Home Screen)
- PWA: `vite-plugin-pwa` with `strategies: 'injectManifest'` and `rollupFormat: 'iife'`; custom Workbox service worker `src/sw.js` (precache only, no runtime routes, `skipWaiting` + `clientsClaim`)
- Backend / data: Firebase — Firestore (records), Firebase Storage (photo files), Firebase Auth (email and password), Firebase Hosting
- Firebase project: separate project for this app (KI-012); the project id is in `.firebaserc`, the web config in `.env.local` (`VITE_FIREBASE_*`, git-ignored; `.env.example` lists the names)
- Other libraries: `react-router-dom` (installed, not used yet), `jszip` (backups, loaded on demand)
- Install with `npm install --legacy-peer-deps`
- Repo: https://github.com/Whit19/Keepsake_Inventory (private); all work committed to `main`
- Local folder: `C:\DEV_Projects\Keepsake_Inventory`
- Docs: `dataforge-standards/Keepsake_Inventory/`
- Prototype reference file: `reference/keepsake-inventory.html` inside the code repo (read-only)

## Code layout (`src/`)
- `firebase.js` — init; throws a names-only error if a `VITE_FIREBASE_*` value is missing; Firestore with `persistentLocalCache` + `persistentMultipleTabManager`
- `constants.js` — every constant and UI string (collections, decisions, colours, strings per screen)
- `firestorePaths.js` / `storagePaths.js` — the only places Firestore refs and Storage refs are built
- `AuthContext.jsx` — sign-in state and access (`loading` · `signedOut` · `pending` · `active` · `error`)
- Hooks: `useItems`, `useTaxonomy`, `useFamilyMembers`, `useUsers` (admin only), `useViewMode`
- Writes: `itemsWrite.js`, `saveItem.js` (photo-safe save order), `itemPhotos.js`, `imageResize.js`, `taxonomyWrite.js`, `familyWrite.js`, `usersWrite.js`, `backupExport.js`
- Screens: `SignInScreen`, `PendingApprovalScreen`, `ItemList`, `ItemViewer` (+ `ZoomableImage`), `ItemForm` (+ `PhotoPicker`), `MenuScreen`, `CategoriesScreen`, `FamilyScreen`, `PeopleScreen`, `BackupScreen`
- `App.jsx` — auth gate, then a simple screen switch; the items subscription and view mode live here so the list never reloads when going back

## Data model (Firestore)
All refs go through `firestorePaths.js`; all constants live in `constants.js` (Master Protocol Section 8).

**`items/{itemId}`** — the id is generated before the write so photos can upload first (KI-021)

| Field | Type | Notes |
|---|---|---|
| `name` | string | Shown as "Description" in the UI; required |
| `quantity` | number | integer ≥ 1, default 1; a set is one record (KI-004) |
| `category`, `subcategory` | string | The category and sub-category **names** (not ids) (KI-006, KI-023) |
| `makerMark` | string | Maker's mark / brand, free text (KI-007) |
| `isAntique` | boolean | Per-item checkbox |
| `decision` | string | `review` (default) · `donate` · `sell` · `keep` · `use` |
| `decisionDetail` | string | One follow-up answer; for `keep`, a name from the Family members list (KI-017, KI-018) |
| `decisionDate` | timestamp | Set automatically on create (if not `review`) and whenever `decision` changes |
| `notes` | string | Condition, story, appraisal notes |
| `photos`, `measurePhotos` | array of `{ path, url }` | Storage path plus download URL; first photo is the cover (KI-021) |
| `createdBy`, `updatedBy` | uid | Required by the rules (see below) |
| `createdAt`, `updatedAt` | timestamp | `serverTimestamp()`; `updatedAt` set on every save |

- The list is ordered by `updatedAt` descending. Firestore leaves out documents that lack the `orderBy` field, so every write sets `updatedAt`.

**`settings/taxonomy`** — `{ categories: [{ id, name, subcategories: [string] }], updatedBy, updatedAt }`. Order is the display order. Until it is first saved, the app uses the built-in default list (KI-006).
**`settings/familyMembers`** — `{ members: [{ id, name }], updatedBy, updatedAt }`. People an item can be kept for; separate from who can sign in (KI-017).
**`users/{uid}`** — `{ email, displayName, role ('admin' | 'editor'), active (boolean), createdAt, updatedAt }`. Field names are case-sensitive (`displayName`).

## Security rules (deployed)
**Firestore**
- Helpers: `isSignedIn()`, `isActive()` (signed in and `users/{uid}` exists with `active == true`), `isAdmin()` (active and `role == "admin"`)
- `items`: read for active users; create when `createdBy` and `updatedBy` equal the caller; update when `updatedBy` equals the caller and `createdBy` is unchanged; delete admin only
- `settings/taxonomy`: read and write for active users
- `settings/familyMembers`: read for active users, write admin only
- `users/{uid}`: read by an admin or the person themselves; write admin only
- Everything else denied

**Storage**
- `items/{itemId}/{kind}/{fileName}`: read and delete for active users; create and update for active users when the file is an image under 10 MB. Active status is checked with `firestore.get()`, which needs the Storage service to be allowed to read Firestore (an IAM grant; proven working by a real upload). The `{kind}` match is broader than the two folders used (KII-013).
- Everything else denied

## Auth & access (KI-013 – KI-016)
- `authLoading` clears inside the `onAuthStateChanged` callback before any Firestore work (offline cold-start rule).
- A live snapshot on `users/{uid}` gives the profile: exists → `loaded`; missing as confirmed by the server → `missing` (shows "Waiting for approval"); missing but only from the local cache → `error` ("Can't check your access"), so an approved person offline on a new device is not told they are unapproved. The listener stays open and corrects itself when the server answers.
- People & access (admin): lists `users`, changes role or access, sends a password-reset email, adds a person by User UID. The admin's own row cannot be changed.

## Photos (KI-008, KI-021)
- Resized on the device: longest edge ≤ 1600 px (never upscaled), JPEG quality 0.82, EXIF rotation respected (`createImageBitmap(..., { imageOrientation: 'from-image' })`).
- Stored at `items/{itemId}/photos/<time>-<random>.jpg` and `items/{itemId}/measure/…`, uploaded with content type `image/jpeg`.
- Save order: upload new files → write the item → delete removed files. If an upload or the write fails, files uploaded in that save are deleted again. Deleting an item deletes its photo files (best effort).
- One file input, `accept="image/*"`, `multiple`, no `capture` attribute — iPhone offers Take Photo and Photo Library.
- Viewer: one large photo with pinch, one-finger drag when zoomed, double-tap (1x ↔ 3x), mouse wheel and − / + buttons, 1x to 6x; thumbnail rows for photos and measured pictures. The list shows the cover photo only.
- Not built: queue and retry for uploads on weak signal; a failed upload stops the save with an error.

## Backup (KI-022)
- Menu → Download backup builds one zip in the browser: `data.json` (items, categories, family members; timestamps as ISO; photo paths only, no download URLs), `items.csv` (UTF-8 with BOM for Excel), `photos/<itemId>/<photos|measure>/<file>`, and `missing-photos.txt` if any photo failed. At most 4 downloads at once; zip stored without compression.
- Browser downloads from Storage need a CORS configuration on the bucket: `cors.json` in the repo (GET only, the app's hosting origins and the local dev address), applied once with `gcloud storage buckets update gs://<bucket> --cors-file=cors.json` from Google Cloud Shell and checked with `buckets describe`.
- Backup zips are git-ignored (`keepsake-inventory-backup-*.zip`).

## PWA / iPhone / hosting
- Master Protocol Section 9: `injectManifest` + `iife`; `firebase.json` sends `Cache-Control: no-cache` for `index.html`, `sw.js` and `manifest.webmanifest`, and `immutable` for `/assets/**`; white-background icons at 180 (apple-touch-icon in `index.html`), 192 and 512 px (manifest, purpose `any`, no maskable); `maximum-scale=5.0`.
- No `window.confirm()` / `prompt()` / `alert()` — inline confirmations everywhere (KII-003 resolved).
- Deploy: `npm run build`, then `firebase deploy --only hosting`. Rules: `firebase deploy --only "firestore:rules,storage"` (quote the list in PowerShell).
- After a deploy, the installed app may show the old version until it is closed and reopened once or twice (service worker update).
- Bundle: main chunk about 992 KB (297 KB gzipped), jszip in its own lazily loaded chunk (KII-007).

## Migration (KI-010) — not started
- The prototype's **Export data (.json)** writes `{ exportedAt, itemCount, items, taxonomy }`; photos are base64 data URLs inside each item.
- A one-time import script will decode each photo to a Storage file, write items to Firestore in the shape above, and load the category list. The prototype's `decisionDetail` was an object (and used different "still in use" values); the import must map it to the single text field (KI-018).

## Carried over from the prototype
- Done: category / sub-category dropdowns, Antique checkbox, photos, measured pictures, description, quantity, maker's mark, decision with follow-up and date, notes; manage-categories panel (rename cascades to items, delete, reorder with arrows, duplicate, comma-separated bulk add with a visible Add button).
- Not yet: decision and category filters with counts, quick decision change from the list, showing the real save error (KII-012).
