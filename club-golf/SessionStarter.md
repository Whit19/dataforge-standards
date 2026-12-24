# SessionStarter.md — Club Golf Platform
**Protocol:** Load MASTER_CLAUDE_PROTOCOL.md before this file.
Repo: github.com/Whit19/dataforge-standards
**Load this at the start of every session to restore full context.**
*Last updated: 2026-12-24 — Session 36 complete (redesign, 14 new games, group leaderboard, course search; all live)*

---

## What We're Building
Club Golf — a player-first, multi-tenant PWA for golf game scoring, format variety, and personal history. Initial focus: 6-Point Game at Tripoli Golf Club. Platform goal: multi-club, format library, EZ Games, subscription monetization.

**The north star: "The player's app — not the pro's app."**

**Firebase project ID:** `club-golf-9f946`
**Local project path:** `C:\Dev_Projects\club-golf`
**Stack:** React 19 + Vite, Firebase (Firestore, Auth, Hosting, Cloud Functions), same patterns as UP Golf PWA
**Club ID (v1):** `club-golf-v1` (stored in localStorage key: `cg_club_id`)

---

## Background
Built by Tom Junker, who also built UP Golf PWA (fully deployed, 32 players, Phase 7 in progress). All core patterns proven. Do not re-litigate proven architecture decisions.

**Platform vision defined May 2026:**
- Club Golf is the platform; "Club Golf" is the brand (no club-name suffix in v1)
- Each club gets its own Firestore-scoped instance
- Player-first: any member can create games; no pro shop control layer
- Format library with configurable options (not fully custom engines)
- One primary format + optional side games per game
- Scheduled → Active → Complete game lifecycle
- Hybrid monetization: free tier + Pro subscription + per-event option

---

## Current Status
**Session 36 complete. Everything through [PR 19](https://github.com/Whit19/club-golf/pull/19) is live on club-golf.app.** Hours are in TimeLog.md.

### What's working
- **Look and navigation:** forest green and gold; tabs Home / Games / New game / Leaderboard / Profile; Info at the top of Home; user guide at `/guide`
- **Scoring:** whole hole on one screen, turn the phone for the scorecard, carries on without signal
- **Games:** 6-Point, Best Ball Match, Nassau, Vegas, Dice, Skins, Stableford, Best Balls, Stroke Play, 4-Club, field skins, field Vegas, Shamble, Alternate Shot, Chapman
- **Side games:** birdie pool, low round, closest to the pin, junk
- **Several groups:** one event with a live leaderboard, each group with its own scorer
- **Men's League:** tagged games, teams uploaded per year from a file
- **New game:** Setup, Teams, options, Review; favorites plus a drop-down of all games; the three possible pairings; handicap update from GHIN
- **Courses:** search and import with admin review; strokes and par from each player's own tees
- **Members:** invites, bulk resend, decline link, deactivate/reactivate, role, home course; full GHIN sync by an admin with a weekly reminder
- **Guests:** one game from its direct link only

### Known remaining items
- [ ] One member's GHIN name includes a middle initial, so the sync can't find them. Update by hand in Roster or rename the member to match
- [ ] Keep inviting members from the To Invite tab and watch delivery (CGI-042)
- [ ] Open issues CGI-097 to CGI-104 in IssuesTracker.md

### Next session priorities
1. Play the new games signed in, and check offline scoring on a real iPhone (CGI-097, CGI-098)
2. Confirm or change the starting settings Claude picked for the new games (CGAD-076)
3. Try the team upload with a real Golf Genius file (CGI-103)
4. Fill the season stats gap (CGI-099), then season standings for Men's League

Phases and their order are in ProjectRoadmap.md. **Now: finishing Phase 4 (formats) and Phase 5 (Men's League).**

---

## Data Model Notes (critical — don't forget)
- `holes[n].scores[playerId]` is `{ gross, net }` object — NOT a plain number
- Member doc IDs are auto-generated (NOT Firebase Auth UIDs) — uid is stored as a field
- `member.stats` is NESTED — `stats.all` (lifetime) + `stats[year]` (e.g. `stats.2026`)
- `member.handicapIndex` — number | null — blank stays null, never 0
- `member.handicapUpdatedAt` — Firestore Timestamp | null
- `member.hiSyncStatus` — 'synced' | 'not_found' | 'error' | null — written by syncHandicaps
- `clubs/{clubId}/profile/profile` — correct 4-segment path for club profile doc
- `lastHiSync` field on club profile doc: `{ ranAt, updatedCount, notFoundCount, errorCount, ranBy, dryRun }`
- Plus handicaps stored as negative numbers (e.g. -3.5 for +3.5 HI)
- Other games' stats sit at `member.stats.formats[gameType]`; 6-Point stays at `stats.all` and `stats[year]`
- `games.eventId` links a group to `events/{eventId}`; the leaderboard is computed, never stored
- Men's League teams are in `leagueTeams/{season}`; 2026 is still read from `member.tnmlTeam`, so leave those values alone
- `GAME_STATUS` three values: `SCHEDULED`, `ACTIVE`, `COMPLETE`
- Team assignment stored per player via `teamForSlot(slotId)` — reads from `teamAssignment` state, not slot.team

---

## Key Product Decisions (Final)

| ID | Decision |
|----|----------|
| CGAD-001 | Multi-tenant from day one — all data under clubs/{clubId} |
| CGAD-049 | Game edit access restricted to creator + admins |
| CGAD-051 | GHIN sync is admin-triggered (not scheduled); weekly reminder email Monday 8 AM Central |
| CGAD-052 | NewGamePage redesigned as 4-step wizard: Setup / Teams / Settings / Review |
| CGAD-053 | Inline HI editing with immediate Firestore write-back; guests local only |
| CGAD-054 | Per-game GHIN sync scoped to 4 players; cascading search; guest state picker; disambiguation |
| CGAD-055 | Bulk "Resend All Expired" invite action in RosterPage |
| CGAD-056 | Member invite decline/opt-out flow — one-click link, reuses inviteStatus:'skip' + declinedInvite flag |
| CGAD-057 | App code goes through a PR; docs go straight to main |
| CGAD-058 | Order: redesign, formats, Men's League, multi-club |
| CGAD-059 | TNPL layout in forest green and gold; one-screen scoring |
| CGAD-060/061 | Extra points count on top of a basket; a net birdie can complete one |
| CGAD-066 | Higher-par tees get the difference as strokes |
| CGAD-069 | An unclear house rule becomes an option |
| CGAD-073 | Group leaderboard: an event holds ordinary games |
| CGAD-076 | New-game settings are Claude's defaults, not confirmed |

Full rationale in DecisionLog.md. Next available ID: **CGAD-079**

---

## Tech Stack Notes
- **Production URL:** `https://club-golf.app`
- React 19 + React Router 7 + Vite 8; unit tests with `npm test`
- Firebase (Firestore, Auth, Hosting, Cloud Functions — Node.js 24, v2 API)
- `npm install --legacy-peer-deps` always
- PowerShell: no `&&` chaining
- All Firestore refs through `firestorePaths.js`
- Cloud Functions: `syncHandicaps` timeout 540s; `sendHiSyncReminder` scheduled every monday 13:00 UTC; `declineInvite` (public, no auth) added for member opt-out
- All outbound email links build from a single `APP_BASE_URL` constant (`https://club-golf.app`) in functions/index.js — never hardcode a domain per-link (CGI-096)
- Club profile doc path: `clubs/{clubId}/profile/profile` (4 segments)
- GHIN API: unofficial consumer API — credentials passed at call time, never stored
- GHIN `parseGhinHI` helper: treats "NH" and non-numeric values as null
- Deploy `firestore:rules` before or with hosting whenever the rules changed
- Course lookup needs `[env var: GOLFCOURSEAPI_KEY]` in the functions environment
- GHIN roster search cascade: Tripoli+WI → WI only
- GHIN guest search: single state passed from client (guest.state), defaults to null (all states attempted)
- GHIN `syncHandicaps` return shape: `{ updated, notFound, errors, notFoundNames, errorNames, dryRun, updates, guestUpdates, ambiguous }`

---

## Session Workflow
1. Fetch the protocol and all project docs
2. Read the relevant BestMethods.md section before starting a feature
3. Settle design and data model decisions first
4. App code: branch, pull request, Tom's review, merge, then deploy (CGAD-057)
5. Docs: only when Tom says "update the docs", straight to `main`
