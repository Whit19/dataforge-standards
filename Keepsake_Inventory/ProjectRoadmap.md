# Keepsake Inventory — Project Roadmap

**Last updated:** 2026-11-30

## Phase 0 — Kickoff [DONE]
- [x] Single-file prototype built and tested on iPhone (reference only, KI-002)
- [x] Claude Project "Keepsake Inventory" created; local folder `C:\DEV_Projects\Keepsake_Inventory` created
- [x] 7 standard docs drafted
- [x] Confirm repo name (KI-003); create private repo `Keepsake_Inventory` under `Whit19`
- [x] Commit the 7 docs to `dataforge-standards/Keepsake_Inventory/`
- [x] Paste the Project Instructions snippet into the Claude Project
- [x] Notion Projects row (Status Planning), local folder and repo URL added
- [x] `.gitignore` covers `.env`, `node_modules`; confirm no secrets in any committed file
- [x] Copy `pwa-firebase-rules` into `.claude/skills/`
- [ ] Rescue prototype data with Export data (.json) (KII-002) — not confirmed

## Phase 1 — Discovery / Requirements [DONE]
- [x] Fields, decision flow, category model, set handling, photo and zoom requirement (KI-004 – KI-008)
- [x] Auth model: individual logins (KI-009 → KI-013)
- [x] Roles: who can edit and delete (KI-014)
- [x] "Keep in family" recipient list (KI-017)
- [x] Whether appraisers / estate-sale helpers need a printable or CSV export — partly met: the backup includes `items.csv` (KI-022); a printable report is not requested

## Phase 2 — Core build [MOSTLY DONE]
- [x] Separate Firebase project; Vite/React scaffold; Firebase SDK init; `firestorePaths.js` / `constants.js`; PWA manifest, service worker, icons
- [x] Auth with closed sign-up; Firestore and Storage rules deployed
- [x] Item create / edit / delete with category and sub-category dropdowns, quantity, maker's mark, Antique checkbox
- [x] Photo capture, client-side resize, upload to Storage; measured-pictures group
- [x] Full-screen viewer with pinch-zoom (KI-021). The list shows a cover photo only; the swipeable card carousel was replaced by the compact list plus the viewer (KI-019)
- [x] Decision flow in the form: default Needs Review, one follow-up per decision, automatic decision date (KI-018)
- [ ] Quick decision change from the list (DecisionSheet mockup)
- [ ] **Decision and category filters with counts on the home screen** — first task next session (see the home-screen mockup)
- [ ] Search
- [x] Manage-categories panel (rename, delete, reorder, duplicate, bulk add) and family-member list
- [x] Inline confirmations only (no `confirm()` / `prompt()`) (KII-003 resolved)
- [x] Export — delivered as the zip backup, not plain JSON (KI-022)
- [x] People & access screen for the admin (KI-015)
- [x] Deployed to Firebase Hosting and installed on an iPhone
- [ ] Upload queue and retry on weak signal (today a failed upload stops the save and shows an error)

## Phase 3 — Migration [NOT STARTED]
- [ ] One-time import script: prototype JSON → Firestore items and taxonomy, photos → Storage files
- [ ] Spot-check item count and a sample of photos after import

## Phase 4 — Polish / launch [NOT STARTED]
- [ ] Install walkthrough for each family member (Safari → Share → Add to Home Screen). An invite message template exists and a test person was invited
- [ ] Offline and weak-signal behavior checked inside the house
- [ ] Add family members as users (People & access) and hand off
