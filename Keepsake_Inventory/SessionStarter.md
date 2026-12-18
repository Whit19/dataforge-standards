# Keepsake Inventory — Session Starter
**Protocol:** Load MASTER_CLAUDE_PROTOCOL.md before this file.
Repo: github.com/Whit19/dataforge-standards

**Project:** Keepsake Inventory — a PWA for documenting and tracking family members' assets
**Status:** Built and deployed; in family testing. Installed on an iPhone Home Screen, signed in as the admin, test item with a photo saved, backup zip with photos downloaded.
**Last updated:** 2026-12-18

## One-line description
A PWA that helps a family document household assets (starting with silver and furniture) — photos, measured photos, maker's marks — and decide what to donate, sell, keep in the family, or keep using, ahead of an older relative downsizing.

## Current status
- **Live:** React + Vite + Firebase PWA on Firebase Hosting, its own Firebase project (KI-012). Code repo `Keepsake_Inventory` (private), all work committed to `main`.
- **Built:** sign-in, waiting-for-approval, item list (compact and expanded), item viewer with zoom, add/edit item form with photos and measured pictures, Menu, Manage categories, Family members, People & access (admin), Download backup. Details in TechnicalArchitecture; checklist in ProjectRoadmap.
- **Not built yet:** home-screen filters with counts, quick decision change from the list, search, prototype data import (Phase 3), offline check in the house and family rollout (Phase 4).

## Key dates
- Downsizing is "soon"; no firm date recorded. Add one here when known — it sets how much of the inventory must be done first.

## Next priorities
1. **First thing next session: add the filters on the home screen, as shown in the home-screen mockup in the Design canvas artifact** — decision and category filters with counts (ProjectRoadmap Phase 2).
2. Quick decision change from the list (the DecisionSheet mockup).
3. Unapproved-account check with a second test account (KII-005).
4. Prototype data import (Phase 3) — not ready: Tom to confirm where the exported JSON file is.
5. Family rollout and the offline / weak-signal check in the house (Phase 4).
6. Housekeeping: icon colour (KII-010), bundle size (KII-007), npm audit review (KII-006), optional Storage rules tightening (KII-013), notification email wording (KII-008).

## Key decisions so far
See DecisionLog.md — KI-001 through KI-023. Headlines:
- **KI-001:** React + Vite + Firebase, delivered as an installable iPhone PWA.
- **KI-005 / KI-018:** Needs Review default, then Donate / Sell / Keep in family / Still in use, each with one follow-up and an automatic decision date.
- **KI-006:** categories, sub-categories and the Antique flag are editable data.
- **KI-013 – KI-015:** individual admin-managed logins (sign-up closed); `admin` and `editor` roles; a person is approved only when `users/{uid}` exists with `active: true`.
- **KI-017:** "Keep in family" picks from an admin-managed Family members list.
- **KI-022:** backup is one zip (data, CSV, photos) with no photo download links.

## Open questions
- None blocking. Whether to add a `pendingUsers` waiting list later (KI-016).
