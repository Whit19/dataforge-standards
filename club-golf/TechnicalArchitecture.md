# TechnicalArchitecture.md — Club Golf Platform
**Full technical spec: data models, file structure, Firestore paths, auth, calc engines, design system**
*Last updated: 2026-12-24*

---

## Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Frontend | React 19 + Vite 8 | Hooks only, no class components |
| Styling | CSS Variables — global stylesheet (index.css) | No CSS modules |
| Routing | React Router v7 | |
| PWA | vite-plugin-pwa (injectManifest strategy) | `rollupFormat: 'iife'` — required |
| Backend / DB | Firebase Firestore | Real-time `onSnapshot`; native offline persistence |
| Auth | Firebase Auth (email/password) | |
| Hosting | Firebase Hosting | Blaze plan; CDN-backed |
| Functions | Firebase Cloud Functions (Node.js 24, v2 API) | |
| Email | Nodemailer + Gmail App Password | `[env var: GMAIL_APP_PASSWORD]` |
| Course data | GolfCourseAPI | Server-side only, `[env var: GOLFCOURSEAPI_KEY]`; free plan is 35 requests a day |
| Fonts | Barlow, Barlow Semi Condensed | Bundled with the app |
| Tests | `node --test` | `npm test`, covers `src/utils` |
| Package mgmt | npm — always `--legacy-peer-deps` | |

**Local project path:** `C:\Dev_Projects\club-golf`
**Firebase project ID:** `club-golf-9f946`
**Production URL:** `https://club-golf.app` (custom domain live 5/31/26 — GoDaddy DNS + Firebase Hosting SSL)
**PowerShell:** No `&&` chaining — run commands sequentially
**uuid package:** installed — used for gameId, readOnlyToken, invite tokens

---

## Critical Build Rules

All of these are workspace-wide rules, not club-golf-specific — see Master
Protocol Sections 7 (PowerShell), 8 (Firebase/Firestore), and 9 (PWA) for
the full, current list. Not re-copied here; see **Known Pitfalls** below
for lessons genuinely specific to this project.

---

## PWA Update Banner Pattern
```js
// In App.jsx
import { useRegisterSW } from 'virtual:pwa-register/react';

const { needRefresh: [needRefresh], updateServiceWorker } = useRegisterSW();

// Render when needRefresh is true:
// Fixed banner at top: "A new version is available" + "Update Now" button
// Button calls: updateServiceWorker(true)
```
- Uses `vite-plugin-pwa/react` — no SW file changes needed
- Only appears when app is open during a deploy and new SW is waiting
- Members who are fully closed get the update automatically on next open

---

## iOS Safe Area Rule
**Every page root div must use `className="page-container"`**
- Applies `padding-top: max(1rem, env(safe-area-inset-top))`
- Never add additional safe-area padding inside page-specific headers
- **Exceptions:** JoinPage (`.join-page`), ScorecardView (`position: fixed` full-viewport)
- **Wide pages** (e.g. RosterPage): use `className="page-container page-container--wide"` to remove 480px max-width cap

---

## iOS Date Input in Flex Container
```css
/* On the input itself */
input[type="date"] {
  -webkit-appearance: none;
  appearance: none;
  min-width: 0;
}
/* On the parent flex div */
.date-wrapper {
  min-width: 0;
}
```

---

## Fixed Header Height Pattern
```js
const headerRef = useRef(null);
const [headerHeight, setHeaderHeight] = useState(56);
useEffect(() => {
  const el = headerRef.current;
  if (!el) return;
  const ro = new ResizeObserver(() => setHeaderHeight(el.offsetHeight));
  ro.observe(el);
  return () => ro.disconnect();
}, []);
// Scrollable container:
<div style={{ paddingTop: headerHeight + 10 }}>
```
**Critical:** Use `el.offsetHeight` NOT `contentRect.height`.

---

## Clipboard API Fallback
```js
async function copyToClipboard(text) {
  try {
    if (navigator.clipboard?.writeText) {
      await navigator.clipboard.writeText(text);
    } else {
      const el = document.createElement('textarea');
      el.value = text;
      el.style.position = 'fixed';
      el.style.opacity = '0';
      document.body.appendChild(el);
      el.select();
      document.execCommand('copy');
      document.body.removeChild(el);
    }
  } catch (_) {
    // Silent fail
  }
}
```

---

## Roster Horizontal Scroll Pattern
```jsx
<div className="page-container page-container--wide">
  <div className="admin-layout">
    <div className="admin-layout__list">        {/* overflow-y: auto only */}
      <div className="roster-table-scroll">     {/* overflow-x: auto */}
        <table className="data-table">...</table>
      </div>
    </div>
  </div>
</div>
```

---

## HI Age Pattern
```js
function hiAgeDays(updatedAt) {
  if (!updatedAt) return Infinity;
  return Math.floor((Date.now() - updatedAt.toMillis()) / 86400000);
}
// Color coding: <15d = var(--color-primary), 15–30d = #E6A817, 30+d or null = var(--color-danger)
```
- Always guard for null before calling `toMillis()`
- `handicapUpdatedAt` is written on: ProfilePage `saveHI`, `useRoster` `addMember`/`updateMember`, NewGamePage auto-fill slot 0
- Backfilled from `createdAt` for bulk-imported members via `backfillHandicapUpdatedAt.cjs` (run 5/29/26)

---

## Cloud Functions

| Function | Trigger | Auth Required | Purpose |
|----------|---------|---------------|---------|
| `sendInvite` | onCall | Admin | Generates invite token, emails member |
| `claimInvite` | onCall | No (public) | Validates token, creates Auth account, links UID |
| `deleteMember` | onCall | Admin | Deletes Auth account + Firestore member doc |
| `deactivateMember` | onCall | Admin | Disables Firebase Auth account; sets inviteStatus:'skip' on member doc |
| `reactivateMember` | onCall | Admin | Re-enables Firebase Auth account; sets inviteStatus:'accepted' on member doc |
| `declineInvite` | onCall | No (public) | Validates decline token, sets member `inviteStatus:'skip'` + `declinedInvite:true` + `declinedAt`, clears `inviteToken` |
| `syncHandicaps` | onCall, `timeoutSeconds: 540` | Yes | Logs into GHIN with admin-supplied credentials (`clubId`, `email`/`username`, `password`), then for each active member (or a `memberIds`-scoped subset) and any `guestNames` passed in, searches GHIN by first/last name and writes `handicapIndex` + `handicapUpdatedAt` + `hiSyncStatus` back to the member doc (`'synced'` / `'not_found'` / `'error'`). An ambiguous name match returns `candidates` for the client to disambiguate instead of writing anything. Guest lookups return results to the client only — never written to Firestore. `dryRun: true` runs the whole search without writing. A full-roster (non-scoped) run also updates `clubs/{clubId}/profile/profile.lastHiSync` (ranAt/updatedCount/notFoundCount/errorCount/ranBy). Called from `GamesPage`'s admin sync modal and per-game from `NewGamePage`'s SETUP step. |
| `sendHiSyncReminder` | onSchedule, every Monday 13:00 UTC (8 AM Central) | — | Emails the admin a reminder to run the handicap sync for the week |
| `searchCourses` | onCall | Admin | Searches GolfCourseAPI by name (`functions/courseLookup.js`) |
| `getCourseScorecard` | onCall | Admin | Returns one course's scorecard for the admin to review and save |

Admin checks go through `functions/requireAdmin.js`, which reads `clubs/{clubId}/roles/{uid}`.

**After every new function deploy:** Set "Allow public access" manually in Cloud Run console

## Email Link Domain

All outbound email links (invite, join, decline) build from a single
`APP_BASE_URL` constant in `functions/index.js` — never hardcode a
domain inline per-link. This constant is currently set to
`https://club-golf.app`. (CGI-096 — a prior fix that only updated the
email logo image but not the actual link left `inviteUrl` on the raw
Firebase domain for months undetected; consolidating to one constant
prevents links from silently drifting to different domains again.)

---

## Multi-Tenant Architecture

All data scoped under `clubs/{clubId}`. No global collections (v1).

```
clubs/
  {clubId}/
    profile
    members/
    courses/
    games/
    events/
    leagueTeams/
    roles/
```

---

## Firestore Data Model

### clubs/{clubId}/profile
```js
{
  name: string,
  logoUrl: string | null,
  timezone: string,
  createdAt: timestamp,
  subscriptionTier: "free" | "pro",
  subscriptionStatus: "active" | "inactive",
  ownerUid: string,
  primaryCourseId: string | null,
  settings: {
    allowMemberGameCreation: boolean,
    maxRosterSize: number,
  }
}
```

### clubs/{clubId}/roles/{uid}
```js
{ role: "admin" | "member" }
```

### clubs/{clubId}/members/{memberId}

**IMPORTANT:** Member doc IDs are auto-generated Firestore IDs, NOT Firebase Auth UIDs.

```js
{
  name: string,
  email: string | null,
  handicapIndex: number | null,   // null if not set; plus handicaps stored as negative (e.g. -3.5 for +3.5 HI)
  handicapUpdatedAt: timestamp | null,  // written on every HI save (manual or GHIN sync); null = never set
  hiSyncStatus: "synced" | "not_found" | "error" | null,  // set by syncHandicaps Cloud Function; null = never synced via GHIN (e.g. manual-only entry)
  defaultTees: string,
  role: "admin" | "organizer" | "member",
  uid: string | null,
  isGuest: false,
  createdAt: timestamp,
  updatedAt: timestamp,
  lastLoginAt: timestamp | null,

  inviteToken: string | null,
  inviteStatus: "pending" | "accepted" | null | "skip",
  inviteExpiresAt: timestamp | null,
  inviteSentAt: timestamp | null,
  accountCreatedAt: timestamp | null,
  declinedInvite: boolean,        // true if member opted out via decline link (CGAD-056)
  declinedAt: timestamp | null,   // set when declinedInvite becomes true

  favorites: string[],
  favoriteGames: string[],        // gameType values shown first in New game
  homeCourse: { courseId, name, state } | null,  // null = the club's own course (CGAD-067)
  tnmlTeam: string | null,        // no longer written; still read for 2026 teams
  venmoHandle: string | null,

  // NESTED by year — NOT a flat object (CGAD-046)
  stats: {
    all: {
      gamesPlayed: number,
      wins: number,
      losses: number,
      ties: number,
      pointsFor: number,
      pointsAgainst: number,
      birdies: number,
      proxWins: number,
      baskets: number,
    },
    '2026': { /* same 9 fields */ },
    formats: { [gameType]: { all: {...}, '2026': {...} } },  // every game except 6-Point
  }
}
```

**Critical:** `stats` is NESTED. Always access as `memberDoc.stats.all` or `memberDoc.stats[year]`. Never `memberDoc.stats.gamesPlayed` directly.

### clubs/{clubId}/courses/{courseId}
```js
{
  name: string,
  createdAt: timestamp,
  updatedAt: timestamp,
  source: object | absent,       // set when imported from course search
  teeSets: [{
    name: string,              // unique in the course; women's tees end in " (W)"
    gender: string,
    slope: number,
    rating: number,
    par: number,
    holes: [{ holeNumber: number, par: number, strokeIndex: number, yards: number }]
  }]
}
```

### clubs/{clubId}/games/{gameId}
```js
{
  createdAt: timestamp,
  createdBy: string,
  date: string,               // "YYYY-MM-DD"
  courseId: string,
  status: "scheduled" | "active" | "complete",
  savedToHistory: boolean,
  gameType: string,           // see Game Types
  isLeagueGame: boolean,
  eventId: string | absent,   // set when the game is one group of an event
  scorerUid: string | absent, // the member who started a saved game
  settings: { ... },          // only what this game uses (settingsToSave in gameOptions.js)
  teams: { ... },
  players: { [playerId]: { ..., teePar, exactHandicap, courseHandicap, playingHandicap } },
  playerIds: string[],
  holes: { [1-18]: { ... } },
  totals: { A: number, B: number },
  readOnlyToken: string,
  winner: string | null,
}
```
Games without `teePar` on their players were created before that change went live (12/24/26) and use one par for everyone.

### clubs/{clubId}/events/{eventId}
```js
{ createdAt, createdBy, name, date, courseId, gameType, isLeagueGame, settings }
```
Created in one batch with the first group's game. Each group is an ordinary game with `eventId`. The leaderboard is computed from those games by `boardEngine.js` and never stored.

### clubs/{clubId}/leagueTeams/{season}
```js
{ teams: { [memberId]: teamName }, updatedAt }
```
Until 2026 has its own doc, that season is read from `member.tnmlTeam`.

---

## Game Types

| Group | `gameType` values |
|-------|-------------------|
| Two teams | `six_point`, `match`, `nassau`, `vegas`, `dice` |
| Individual | `skins` |
| Leaderboard, one or more groups | `stableford`, `best_balls`, `stroke_play`, `four_club`, `field_skins`, `field_vegas` |
| Leaderboard, two-person teams | `shamble`, `alternate_shot`, `chapman` |

`gameFormats.js` defines the games, `gameOptions.js` their settings and `gameRules.js` their explanations. Side games are in `sideGames.js`. Leaderboard games keep no season stats yet (CGI-099).

---

## Game Status Constants

```js
GAME_STATUS = {
  SCHEDULED: 'scheduled',
  ACTIVE:    'active',
  COMPLETE:  'complete',
}
```

---

## Game Lifecycle

```
SCHEDULED → ACTIVE → COMPLETE
```

---

## NewGamePage Wizard

Steps in `src/components/newgame/`:
1. **Setup** — game (favorites plus a drop-down of all games), course, date, players and tees. Updates handicaps from GHIN for just these players; guest results stay in the game.
2. **Teams** — the three possible pairings, closest match picked. Only for team games.
3. **Options** — the game's settings and any side games.
4. **Review** — players, handicaps and settings before the game is created.

A saved game is edited from Home > Coming up > Edit game.

---

## Navigation (CGAD-059)

Bottom tabs on every signed-in page: **Home / Games / New game / Leaderboard / Profile**. Info opens from the top of Home, and the Admin Panel from Profile.

---

## Scheduling Rules (CGAD-037)

- **Date > today:** Review step shows "Save Game" — always SCHEDULED
- **Date = today:** Review step shows "Start Now" (ACTIVE) or "Save for Later" (SCHEDULED)

---

## Handicap Calculation

```
Course Handicap = round(HandicapIndex × (Slope / 113) + (CourseRating - Par))
strokesReceived = floor((playingHandicap - strokeIndex) / 18) + 1
Net Score = Gross Score - strokesReceived
```

`handicapCalc.js` works out Playing Handicaps in this order:
1. Players on higher-par tees get the difference in par added (not in `own_par` mode).
2. In `differential` mode the lowest handicap is subtracted from everyone; `raw` uses them as they are.
3. A percentage below 100 applies to the unrounded handicaps, then rounds.

Each player uses the par and stroke index of their own tees. A plus handicap gives strokes back, easiest hole first. Two partners sharing one ball use `calcTeamHandicap`.

**Plus handicaps:** Stored as negative numbers (e.g. -3.5 for +3.5 HI). Valid range: -10 to 54.

---

## Scoring Engine Critical Rules

| Rule | Source |
|------|--------|
| `holes[n].scores[playerId]` is `{ gross, net }` — never a plain number | Club Golf v1 |
| Always pass `{ ...game, totals: newTotals }` to stats update | Hole 18 bug |
| `(raw + bonus) × multiplier = total` — bonus before multiplier | CGAD-017 |
| Stats write to BOTH `stats.all` and `stats[year]` | CGAD-046 |
| Stats read: `stats.all` for lifetime, `stats[year]` for per-year | CGAD-046 |
| Totals are recounted from the saved holes on every save | CGAD-078 |
| Extra points count on top of a basket or casket | CGAD-060 |
| `holeSequence` computed as `Array.from({ length: numHoles }, (_, i) => ((startingHole - 1 + i) % 18) + 1)` | CGAD-045 |

---

## Auth Model

| Role | Firebase Auth | Capabilities |
|------|--------------|-------------|
| Admin | Yes | Full access; Admin Panel via ProfilePage button |
| Organizer | Yes | Create/manage games, add foursomes, lock rounds |
| Member | Yes (via invite) | Create games, enter scores, start rounds they're in |
| Guest player | No | Participate by name only |
| Viewer | No | One game, from its direct link |

---

## Member Deactivation / Reactivation

```
Deactivate: admin.auth().updateUser(uid, { disabled: true }) + inviteStatus: 'skip'
Reactivate: admin.auth().updateUser(uid, { disabled: false }) + inviteStatus: 'accepted'
```

---

## Firestore Security Rules

`firestore.rules` in the app repo is the source of truth. Anything not listed is refused (CGAD-077).

| Data | Read | Write |
|------|------|-------|
| Club profile, courses, league teams | Signed in | Admin |
| Roles | Admin | Admin |
| Members | Signed in | Admin; members their own listed fields; handicap and stats fields as scoring needs |
| Games | One game: anyone with its link. Lists: signed in | Create as yourself; change by creator, scorer or admin, or any member while scheduled; delete by creator or admin |
| Events | Signed in | Create as yourself; change or delete by creator or admin |

---

## Offline Scoring (CGAD-078)

`settleOrQueue` in `queuedWrite.js` waits 800 ms for a save, then lets scoring continue while Firestore keeps the write queued. `useGame` exposes `unsent`, which shows "Waiting for signal".

---

## Firestore Indexes Required

| Collection | Fields | Type | Purpose |
|------------|--------|------|---------|
| games | status ASC, createdAt DESC | Composite | activeGames query |
| games | status ASC, date ASC | Composite | scheduledGames query |

---

## Design System

### Brand / UI Colors
| Variable | Value | Usage |
|----------|-------|-------|
| `--color-bg` | #EEF3EE | Page background |
| `--color-surface` | #FFFFFF | Cards |
| `--color-surface-2` | #E1ECE3 | Raised areas |
| `--color-border` | #D5DFD6 | Borders |
| `--color-header` | #123524 | Page header |
| `--color-primary` | #1E6B45 | Green actions and links |
| `--color-primary-dark` | #17563A | Pressed green |
| `--color-accent` | #D9AE4A | Main buttons, stroke badge |
| `--color-text` | #14261C | Text |
| `--color-text-muted` | #52635A | Secondary text |
| `--color-danger` | #B3261E | Destructive actions |
| `--color-gold`, `--color-basket` | #85600F | Gold text, basket |
| `--color-recrack` | #C62828 | Re-crack |
| `--team-a` | #1D5A9E | Team A |
| `--team-b` | #A3450B | Team B |

`src/index.css` has the full list, including score colors.

### HI Age Colors (inline style, not CSS variables)
| Age | Color |
|-----|-------|
| < 15 days | `var(--color-primary)` — green |
| 15–30 days | `#E6A817` — amber |
| 30+ days or null | `var(--color-danger)` — red |

### CSS Conventions
- BEM double-dash modifiers: `btn--primary`, `btn--ghost`, `btn--full`, `btn--sm`, `btn--danger`
- Page prefixes: `ng-` (NewGamePage), `rp-` (ResultsPage), `hist-` (HistoryPage), `gc-` (GameCard), `sc-` (ScorecardView), `prof-` (ProfilePage), `sgc-` (scheduled game card), `lb-` (LeaderboardPage)
- No CSS modules — global `index.css` only
- No hardcoded hex in JSX — always CSS variables (exception: HI age amber `#E6A817` has no variable)

---

## Routing Structure

```
/                           → redirect to /games
/login                      → LoginPage (public)
/join                       → JoinPage (public — invite claim)
/decline                    → DeclinePage (public — invite opt-out)
/games                      → GamesPage (protected)
/games/new                  → NewGamePage (protected)
/games/:gameId              → ScoreEntryPage (protected)
/games/:gameId/results      → ResultsPage (protected)
/events/:eventId            → EventPage (protected — group leaderboard)
/history                    → HistoryPage (protected)
/leaderboard                → LeaderboardPage (protected)
/profile                    → ProfilePage (protected)
/info                       → InfoPage (protected)
/guide                      → GuidePage (protected; /ClubGolf_UserGuide.html redirects here)
/settings                   → Coming soon (protected)
/admin                      → AdminPage (admin only)
/admin/roster               → RosterPage (admin only)
/admin/course               → CoursePage (admin only)
/admin/club                 → ClubProfilePage (admin only)
/admin/teams                → LeagueTeamsPage (admin only)
/view/:gameId               → ViewerPage (public)
```

---

## File / Folder Structure

```
club-golf/
├── functions/      index.js, courseLookup.js, requireAdmin.js, .env (never committed)
├── public/         icons, robots.txt, firebase-messaging-sw.js
├── scripts/        one-off data scripts, already run
├── src/
│   ├── components/ courses, game, home, newgame, results, roster, shared, teams
│   ├── hooks/      useAuth, useClubProfile, useCourse, useEvents, useGame, useInstallPrompt,
│   │               useLeagueTeams, useRoster, useSidewaysPhone
│   ├── pages/      one file per route
│   ├── utils/      logic below, each engine with a *.test.js beside it
│   ├── App.jsx, main.jsx, firebase.js, index.css
├── firebase.json, firestore.rules, firestore.indexes.json, vite.config.js
```

| `src/utils` files | Purpose |
|-------------------|---------|
| `constants`, `firestorePaths` | Shared values and every Firestore ref |
| `gameFormats`, `gameOptions`, `gameRules` | Games, their settings, their explanations |
| `sixPointEngine`, `crackEngine`, `matchEngine`, `skinsEngine`, `diceEngine` | Scoring for games within a group |
| `boardEngine`, `fieldSkins` | Leaderboard games across groups |
| `sideGames`, `gameStanding`, `holeEntry`, `handicapCalc`, `pairings` | Side games, live standing, hole entry, handicaps, teams |
| `courseImport`, `homeCourse`, `leagueTeams`, `readSheet`, `roster` | Course import, home course, team upload, roster |
| `queuedWrite`, `statsUtils`, `leaderboard`, `homeSummary`, `names`, `shareGame` | Offline saves, stats, leaderboard, Home, labels, sharing |

---

## Known Pitfalls

Project-specific lessons only — workspace-wide rules (PowerShell `&&`,
OneDrive, `--legacy-peer-deps`, `injectManifest`/iife, `window.confirm()`,
offline cold-start, `firestorePaths.js`, Cloud Function public access) live
in Master Protocol Sections 7–9, not duplicated here.

| Pitfall | Note |
|---------|------|
| `position: sticky` | Unreliable in flex overflow — use `position: fixed` |
| ResizeObserver | Use `el.offsetHeight` not `contentRect.height` |
| Stats on hole 18 | Always pass `{ ...game, totals: newTotals }` |
| Stats shape — NESTED not flat | `stats.all.gamesPlayed` NOT `stats.gamesPlayed` |
| Deactivated member uid | Keep uid on member doc through deactivation |
| handicapUpdatedAt — guard null | Always check before calling `.toMillis()` |
| ProfilePage saveHI — plus handicaps | Valid range is -10 to 54, not 0 to 54 |
| useRoster addMember — null HI | Store null when blank, never default to 0 (CGAD-041) |
| NewGamePage auto-fill slot 0 | Must include handicapUpdatedAt in the setSlots patch |
| `httpsCallable` client-side timeout | Defaults to ~70s, independent of the Cloud Function's own `timeoutSeconds` — must be set explicitly via the `timeout` option on the client call to match the server config |
| Email/link domains | Must share one constant (`APP_BASE_URL`) — otherwise individual links can silently drift to different domains over time (CGI-096) |

---

*Last updated: 2026-12-24 — Session 36. Read from the app at commit e56430c.*
