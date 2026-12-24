# ProjectRoadmap.md — Club Golf Platform
**Phased build plan — updated 2026-12-24**

---

## Phase Overview

| Phase | Name | Status |
|-------|------|--------|
| Phase 1 | 6-Point Game MVP | ✅ Complete |
| Phase 1H | Club Profile & Platform Foundation | ✅ Complete |
| Phase 2 | Full Member Roster + Auth | ✅ Complete |
| Phase 2I | GHIN Handicap Sync | ✅ Complete |
| Phase 3 | Redesign + One-Screen Scoring | ✅ Complete (live 12/21/26) |
| Phase 4 | Format Library + EZ Games | 🔄 In Progress — games built, extras remain |
| Phase 5 | Thursday Night Men's League | 🔄 Started — league games and teams built |
| Phase 6 | Multi-Club, Launch + Monetization | 🔲 Not Started |

Order set by CGAD-058. Phases were renumbered on 12/24/26: the redesign took Phase 3, and formats, Men's League and launch each moved down one. Older entries in DecisionLog and IssuesTracker may use the old numbers.

---

## Phase 1 — 6-Point Game MVP ✅ Complete

### 1A — Project Setup ✅ COMPLETE
### 1B — Auth + Club Setup ✅ COMPLETE
### 1C — Game Creation ✅ COMPLETE
### 1D — Score Entry ✅ COMPLETE
### 1E — Read-Only Viewer Link ✅ COMPLETE
### 1F — Post-Round + History ✅ COMPLETE

### 1G — Admin + Deploy ✅ COMPLETE
- [x] AdminPage, RosterPage, CoursePage
- [x] Firebase Hosting deploy + VS Code shortcut
- [x] BottomTabBar
- [x] PWA icon — Tripoli windmill
- [x] PWA manifest + apple-touch-icon
- [x] Member invite flow (sendInvite / claimInvite / deleteMember)
- [x] JoinPage (/join)
- [x] "Add to Home Screen" prompt
- [x] Game creation open to all members
- [x] Landscape scorecard view
- [x] ResultsPage UX — back arrow + share, context-aware navigation
- [x] Player picker: modal sheet + favorites
- [x] ProfilePage — stats, favorites, preferences, logout
- [x] HistoryPage — All/Mine toggle
- [x] Firestore security rules — roles-based
- [x] Hole 18 stats bug fixed
- [x] Confirm PWA installable on iOS + Android with testers
- [x] Share with pro / initial club testers
- [x] crack.mp3 audio file

---

## Phase 1H — Club Profile & Platform Foundation ✅ Complete

- [x] Define and populate `clubs/{clubId}/profile` Firestore schema + Tripoli doc
- [x] Build `useClubProfile.js` hook
- [x] Add `clubProfileRef` to `firestorePaths.js`
- [x] GamesPage brand header — "Club Golf — {name}" in gold
- [x] Build `ClubProfilePage` (admin only at /admin/club)
- [x] Consistent page header standard — `.page-title` across all pages
- [x] ProfilePage club name reads from profile doc
- [x] clubId travels explicitly in invite link URL param
- [x] CGAD-028 + CGAD-029 added to DecisionLog

---

## Phase 2 — Full Member Roster + Auth ✅ Complete

### 2A — Multi-Course Support ✅ COMPLETE
### 2B — Member Doc: tnmlTeam Field ✅ COMPLETE
### 2C — Scheduled Games + UX Fixes ✅ COMPLETE
### 2E — CSV/Bulk Invite ✅ COMPLETE

### 2D — Member Management ✅ COMPLETE
- [x] Deactivate member — disables Firebase Auth account, sets inviteStatus: 'skip'
- [x] Reactivate member — re-enables Firebase Auth account, restores inviteStatus: 'accepted'
- [x] deactivateMember + reactivateMember Cloud Functions
- [x] Edit role from RosterPage — reads/writes clubs/{clubId}/roles/{uid}
- [x] Not Active tab restored to RosterPage — tab order: Active | Pending | To Invite | Not Active
- [x] Bulk invite status view — covered by RosterPage filter tabs

### 2F — Season Filtering / Leaderboard ✅ COMPLETE
- [x] Per-year stats buckets on member doc: stats.all (lifetime) + stats[year] (e.g. stats.2026)
- [x] statsUtils.js updated to write to both stats.all and stats[year] on every game save
- [x] migrateStats.cjs migration script — run 5/27/26, migrated 16 members
- [x] LeaderboardPage — new dedicated page at /leaderboard
- [x] BottomTabBar — 5 tabs for all users: Games / History / Leaderboard / Profile / Info
- [x] Admin tab removed from BottomTabBar — Admin Panel button added to ProfilePage (admin only)
- [x] HistoryPage — collapsible Club leaders card removed
- [x] App.jsx — /leaderboard route added
- [x] GamesPage stats strip — reads from stats.all (lifetime)
- [x] CGAD-046 + CGAD-047 added to DecisionLog

### 2G — Data Cleanup + HI Age Indicator ✅ COMPLETE
- [x] updateMemberEmails.cjs — 62 member emails corrected from Golf Genius export
- [x] setDefaultTees.cjs — 159 members set to Blue tees
- [x] backfillHandicapUpdatedAt.cjs — 188 members backfilled from createdAt
- [x] HI Age badge in NewGamePage Players step (green/amber/red, between Handicap and Tees)
- [x] HI Updated column + HI Age sort in RosterPage
- [x] handicapUpdatedAt written in ProfilePage saveHI
- [x] handicapUpdatedAt written in useRoster addMember + updateMember
- [x] handicapUpdatedAt written in NewGamePage auto-fill slot 0
- [x] ProfilePage saveHI plus handicap validation fixed (-10 to 54)
- [x] useRoster addMember null HI fix (no longer defaults to 0)
- [x] CGAD-048 added to DecisionLog

### 2H — Infrastructure, Access Control + Home Page ✅ COMPLETE
- [x] Custom domain — `club-golf.app` live via Firebase Hosting + GoDaddy DNS; SSL cert provisioned 5/31/26
- [x] PWA update banner — `useRegisterSW` hook in App.jsx; "A new version is available / Update Now" banner on SW update
- [x] Invite email overhaul — URL updated to `club-golf.app`, iPhone + Android install instructions added
- [x] Admin Venmo handle edit — venmoHandle field added to RosterPage edit panel + updateMember payload
- [x] exportMembers.cjs — exports active_members.csv + pending_members.csv for mail merge
- [x] ClubGolf_UserGuide.html updated — 5-tab layout, Leaderboard tab, HI Age badge, Starting Hole documented
- [x] Game creator access control — only game creator or admin can edit; all others auto-redirect to read-only viewer (CGAD-049)
- [x] GamesPage redesigned as home page — windmill logo header, stats strip, New Game hero button, Games card (live + scheduled rows), 2×2 nav grid (History / Leaderboard / Profile / Info) (CGAD-050)
- [x] BottomTabBar hidden on home page (/games exact route) — CGAD-050
- [x] Games tab renamed to Home (ti-home icon) — CGAD-050
- [x] CGAD-049 + CGAD-050 added to DecisionLog

### 2I — GHIN Handicap Sync ✅ COMPLETE
- [x] syncHandicaps Cloud Function — onCall, auth required, timeout 180s
- [x] GHIN login → bearer token → search per member by first/last name, WI, Tripoli Country Club
- [x] Name splitter: first = parts[0], last = parts.slice(1).join(' ') — handles compound surnames
- [x] Sync scope: all members where inviteStatus != 'skip'
- [x] Writes handicapIndex + handicapUpdatedAt + hiSyncStatus to each member doc
- [x] Writes lastHiSync summary to clubs/{clubId}/profile/profile doc
- [x] Dry run mode — previews results without writing to Firestore
- [x] sendHiSyncReminder scheduled function — every Monday 13:00 UTC (8 AM Central)
- [x] Admin-only "Sync Handicaps" ghost button on home page below Games card
- [x] Sync modal — credential form → running state → results summary (updated/not found/errors)
- [x] NOT FOUND / ERROR badges in RosterPage HI column
- [x] CGAD-051 added to DecisionLog
- [x] NewGamePage redesigned 3-step → 4-step wizard (Setup / Teams / Settings / Review) — Setup consolidates course/date/players/tees/HI confirmation; Teams is a new explicit step with player pool, PH display, 2×2 slot grid (CGAD-052)
- [x] Inline HI editing in Setup step — tap-to-edit number input, validated -10 to 54, immediate Firestore write-back; guest HI edits stay local to the game only (CGAD-053)
- [x] Per-game GHIN sync — "Update handicaps from GHIN" button in Setup step, scoped to just that game's players + guests; guest state picker (full US state list) plus disambiguation for multi-result matches (CGAD-054)

### 2J — Invite Management Refinements ✅ COMPLETE
- [x] Bulk "Resend All Expired (N)" button in RosterPage's Pending tab — sequentially reuses the existing `sendInvite` callable, confirm panel + live progress + success/failure summary (CGAD-055)
- [x] Invite decline/opt-out flow — one-click decline link (same tokenized pattern as accept), new public `declineInvite` Cloud Function, `declinedInvite`/`declinedAt` fields; RosterPage shows a "Declined" badge in Not Active and swaps Reactivate for "Move to To Invite" (CGAD-056)
- [x] Outbound email links (invite/join/decline) consolidated to one `APP_BASE_URL` constant — closes CGI-096, a months-old drift where the invite link itself never actually migrated to the custom domain

---

## Phase 3 — Redesign + One-Screen Scoring ✅ Complete

- [x] New look, navigation and Home (CGAD-059)
- [x] Whole hole scored on one screen
- [x] All remaining screens, and the user guide as an in-app page (CGAD-064)
- [x] Scoring without signal (CGAD-078)
- [x] Basket and extra-point rules corrected (CGAD-060, CGAD-061)
- [x] Per-document security rules and admin-only member functions (CGAD-077, CGAD-068)
- [x] Add member rebuilt, with home course (CGAD-067)
- [ ] Confirm offline scoring on a real iPhone (CGI-097)

---

## Phase 4 — Format Library + EZ Games 🔄 In Progress

### 4A — Game Formats ✅ COMPLETE
- [x] Two teams: Best Ball Match, Nassau, Vegas, Dice
- [x] Individual: Skins
- [x] League and field: Stableford, Best Balls, Stroke Play, 4-Club, field skins, field Vegas
- [x] Two-person teams: Shamble, Alternate Shot, Chapman
- [x] Rules explained in Info and the user guide (CGAD-074)
- [ ] Tom to confirm or change the starting settings (CGAD-076)

### 4B — Side Games ✅ COMPLETE
- [x] Birdie pool, low round, closest to the pin, junk (CGAD-071)

### 4C — Games Across Groups ✅ COMPLETE
- [x] Shared leaderboard for several groups (CGAD-073)
- [ ] Edit rules after creation, tiebreaker, board on the guest link (CGI-102)

### 4D — Choosing Games ✅ COMPLETE
- [x] Favorite games on Profile, drop-down of all games in New game (CGAD-070)

### 4E — Player History per Format 🔄 IN PROGRESS
- [x] Season stats for two-team games and Skins
- [ ] Season stats for the rest (CGI-099)

### 4F — Course Import ✅ COMPLETE
- [x] Course search with admin review (CGAD-065)
- [x] Fair scoring across tees with different pars and stroke indexes (CGAD-066)
- CSV template import dropped; search plus manual entry covers it

### 4G — Later Ideas
- [ ] Wolf, Sixes, Nines, Quota
- [ ] Longest drive, side Nassau, snake

---

## Phase 5 — Thursday Night Men's League 🔄 Started

- [x] League games tagged (CGAD-070)
- [x] Teams uploaded per year from a file (CGAD-072)
- [x] Leaderboard for a league night, through group games
- [ ] Try the upload with a real Golf Genius file (CGI-103)
- [ ] Season structure: dates, weeks, flights
- [ ] Season standings and past seasons
- [ ] Weekly schedule and tee times

---

## Phase 6 — Multi-Club, Launch + Monetization 🔲 Not Started
**~20–30 hours**

### 6A — Multi-Club Infrastructure (course data from the API in CGAD-065)
### 6B — Subscription Billing (Stripe)
### 6C — Multi-Club Admin

---

*Next available Decision ID: CGAD-079*
*Last updated: 2026-12-24 — Session 36*
