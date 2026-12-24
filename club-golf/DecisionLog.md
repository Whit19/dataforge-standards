# DecisionLog.md — Club Golf App
**All significant architecture and product decisions with rationale.**
*Last updated: 2026-12-24 — Session 36 complete (through CGAD-078)*

---

## Decision Format
Each entry includes: ID, title, decision made, rationale, date, and status.

---

## Decisions

### CGAD-001 — Multi-Tenant from Day One
- **Decision:** All Firestore data scoped under `clubs/{clubId}/...`.
- **Rationale:** Monetization model requires per-club isolation.
- **Status:** Final

### CGAD-002 — Separate Firebase Project from UP Golf
- **Decision:** Completely isolated Firebase project and React codebase.
- **Rationale:** Different audience, auth requirements, and monetization. Isolation prevents contamination.
- **Status:** Final

### CGAD-003 — Per-Club Subscription Monetization
- **Decision:** Clubs pay [amount]/month. No per-player payment in v1.
- **Rationale:** Simplest billing model. Club pro/admin is the customer.
- **Status:** Final

### CGAD-004 — V1 Auth: Active Player Accounts + Read-Only Link
- **Decision:** Score enterers have Firebase Auth accounts. Viewers use read-only link.
- **Rationale:** Minimizes onboarding friction for v1.
- **Status:** Final

### CGAD-005 — Manual Handicap Entry for V1
- **Decision:** Admin or player enters handicap index manually. GHIN API deferred to v2.
- **Status:** Superseded by CGAD-051

### CGAD-006 — Single Course for V1
- **Decision:** One course per club for v1. Multi-course deferred to v2.
- **Status:** Superseded by CGAD-036

### CGAD-007 — Net Scores Drive Points (Birdie Mode Configurable)
- **Decision:** Individual Low Net and Team Low Net always use net scores. Birdie mode configurable (3 options).
- **Status:** Final

### CGAD-008 — Reuse UP Golf UI Patterns
- **Decision:** Score entry, group display, results patterns adapted from UP Golf.
- **Status:** Final

### CGAD-009 — Viewer Link: Direct Share + Today's Games Page
- **Decision:** Share button generates read-only link. Club-level Today's Games page lists active games.
- **Status:** Superseded by CGAD-063

### CGAD-010 — Single Admin Role for V1
- **Decision:** One admin role per club. No distinction between club admin and game admin in v1.
- **Status:** Final

### CGAD-011 — Pickable Roster with Guest Player Support
- **Decision:** Persistent roster + per-game guest players. Guests not saved to roster.
- **Status:** Final

### CGAD-012 — Per-Hole Stroke Index Required
- **Decision:** Course setup requires per-hole stroke index (1–18). Used for net score calculation.
- **Status:** Final

### CGAD-013 — CRACK Setting Options (Revised)
- **Decision:** Three CRACK options: Manual Only, Auto Crack, Auto Re-Crack. Configurable holes per game. Mutually exclusive modes.
- **Date:** 4/29/26
- **Status:** Final

### CGAD-014 — Birdie Mode: 3 Options
- **Decision:** Gross Birdie / Net Birdie + Basket / Net Birdie No Basket.
- **Date:** 4/29/26
- **Status:** Final

### CGAD-015 — Configurable Auto-Crack Holes Per Game
- **Decision:** Auto crack holes stored per game as arrays. Any hole 1–18. Default [9, 18].
- **Date:** 4/29/26
- **Status:** Final

### CGAD-016 — Casket
- **Decision:** Optional. Both players gross birdie + sweep = 24 pts. Crack multiplier applies on top.
- **Date:** 4/29/26
- **Status:** Final

### CGAD-017 — Bonus Points: Sandy, Pully, Manual
- **Decision:** Three optional bonus types, all 1 pt, all manual entry. Isolated from basket/casket. (raw + bonus) × multiplier = total.
- **Date:** 4/29/26
- **Status:** Final

### CGAD-018 — Birdie Point: Best Score Wins When Both Teams Have Birdie-or-Better
- **Decision:** Lower score wins birdie point. Eagle beats birdie. Gross beats net at same score. True tie cancels.
- **Date:** 4/29/26
- **Status:** Final

### CGAD-019 — Per-Member Stats: 9 Fields, Gross Birdies Only
- **Decision:** On game complete, statsUtils.js writes 9 increment fields per member. Guest players skipped. Non-blocking.
- **Date:** 5/5/26
- **Status:** Final

### CGAD-020 — Member Invite Flow
- **Decision:** Admin pre-creates roster entries. Members claim their account via a tokenized email invite link. Flow: admin sends invite from RosterPage → Cloud Function emails branded link → member lands on /join → sets password → Firebase Auth account created → UID linked to roster doc → auto sign-in → redirected to /games. Token is single-use, 7-day expiry. Deleting a member removes both Firestore doc and Firebase Auth account via deleteMember Cloud Function.
- **Date:** 5/7/26
- **Status:** Final

### CGAD-021 — All Authenticated Members Can Create Games
- **Decision:** The "+ New Game" button and game creation flow are available to all authenticated members, not admin-only.
- **Date:** 5/7/26
- **Status:** Final

### CGAD-022 — Scorecard View: Orientation-Driven Layout
- **Decision:** Rotating the phone to landscape shows a traditional golf scorecard. Portrait shows points/hole view. Available on ScoreEntryPage, ResultsPage, ViewerPage. No tab switcher.
- **Date:** 5/8/26
- **Status:** Final

### CGAD-023 — Default Crack Setting: AUTO_RECRACK
- **Decision:** New game creation defaults `crackSetting` to `CRACK_SETTING.AUTO_RECRACK`.
- **Date:** 5/11/26
- **Status:** Final

### CGAD-024 — Casket Enabled by Default
- **Decision:** New game creation defaults `casketEnabled` to `true`.
- **Date:** 5/11/26
- **Status:** Final

### CGAD-025 — Leaderboard in HistoryPage as Collapsible Card
- **Decision:** Club leaderboard lives as a collapsible card at the top of HistoryPage, not a separate tab or page.
- **Date:** 5/12/26
- **Status:** Superseded by CGAD-047

### CGAD-026 — Points Leaderboard Sorts by Differential
- **Decision:** The Points tab sorts and displays by points differential (pointsFor − pointsAgainst), not raw pointsFor.
- **Date:** 5/12/26
- **Status:** Final

### CGAD-027 — Favorites Stored on Member Doc
- **Decision:** `favorites: []` array of memberIds stored on the current user's member doc. Managed from ProfilePage and RosterPage. Surfaced in player picker modal.
- **Date:** 5/12/26
- **Status:** Final

### CGAD-028 — Club Profile Doc is Source of Truth for Club Name/Branding
- **Decision:** `clubs/{clubId}/profile` is the authoritative source for club name and branding. Never hardcode club name anywhere in the app.
- **Date:** 5/13/26
- **Status:** Final

### CGAD-029 — App Header Displays "Club Golf — {Club Name}"
- **Decision:** GamesPage brand header shows "Club Golf — {name}" from the club profile doc. Falls back to "Club Golf" while loading.
- **Date:** 5/13/26
- **Status:** Final

### CGAD-030 — Player-First App
- **Decision:** No pro shop control features. Player experience is the primary design target.
- **Status:** Final

### CGAD-031 — One Primary Format + Side Games Only
- **Decision:** No dual primary formats. One primary + any number of opt-in side games.
- **Status:** Final

### CGAD-032 — Scheduled → Active → Complete State Machine
- **Decision:** All games follow a three-state lifecycle. `GAME_STATUS` values: `scheduled`, `active`, `complete`. Games created with a future date are always scheduled. Games created for today offer Start Now or Save for Later.
- **Date:** 5/14/26
- **Status:** Final

### CGAD-033 — Hybrid Monetization
- **Decision:** Free tier + Pro subscription ([amount]/month) + per-event option ([amount]).
- **Status:** Pending Phase 5

### CGAD-034 — Guests: Participate, No Account, No History, Not Billed
- **Decision:** Guest players identified by name only. No Firebase Auth account. Not counted in billing.
- **Status:** Final

### CGAD-035 — tnmlTeam Field on Member Doc (Temporary)
- **Decision:** Add `tnmlTeam: string | null` as a free-text field on the member doc. Admin-editable from RosterPage edit panel. Explicit migration target: Phase 3 league roster structure (`leagues/{leagueId}/roster` entry).
- **Date:** 5/13/26
- **Status:** Superseded by CGAD-072

### CGAD-036 — Multi-Course Support (Manual Entry)
- **Decision:** CoursePage is now a course list view with per-course edit. `useCourseList(clubId)` returns all courses. `useCourse(clubId, courseId?)` loads a specific course by ID, falls back to first if courseId omitted. NewGamePage auto-selects if only one course exists; shows dropdown if two or more. No course API integration in Phase 2.
- **Date:** 5/13/26
- **Status:** Final

### CGAD-037 — Date-Driven Game Scheduling
- **Decision:** Game date is set in the Players step of NewGamePage (defaults to today). If date > today, the Review step shows a single "Save Game" button — the game is inherently scheduled. If date = today, two buttons are shown: "Start Now" and "Save for Later". No explicit "Schedule for Later" toggle — the date drives the behavior.
- **Date:** 5/14/26
- **Status:** Final

### CGAD-038 — Start Round Gated on Foursome Membership or Admin Role
- **Decision:** The "Start Round" button on a scheduled game card is only visible to players whose memberId is in the game's `playerIds` array, or to admins. For shell games with no players set, the button is visible to admins only.
- **Date:** 5/14/26
- **Status:** Final

### CGAD-039 — Plus Handicaps Entered as Negative Numbers
- **Decision:** Plus handicaps (better than scratch) are entered as negative numbers throughout the app (e.g. -3.5 for a +3.5 handicap index). Valid range is -10 to 54.
- **Date:** 5/14/26
- **Status:** Final

### CGAD-040 — inviteStatus Values Define Roster Filter Buckets
- **Decision:** `inviteStatus` on member doc drives four roster filter tabs: `null` = To Invite; `'pending'` = invite sent, not yet claimed; `'accepted'` = account created and active; `'skip'` = deactivated or not flagged for inviting (Not Active). Tab order: Active | Pending | To Invite | Not Active.
- **Date:** 5/15/26
- **Status:** Final

### CGAD-041 — Blank Handicap Index Stored as null, Never 0
- **Decision:** When a member's handicap index is not known or not entered, it is stored as `null` — never defaulted to `0`.
- **Date:** 5/15/26
- **Status:** Final

### CGAD-042 — Stats Only Written on Save Path
- **Decision:** `updateMemberStats` is only called when an organizer chooses "Save" after completing a round. Choosing "Discard" deletes the game doc only — no stats are written.
- **Date:** 5/15/26
- **Status:** Final

### CGAD-043 — GamesPage redesigned as single scrolling feed
- **Decision:** GamesPage is the app home page. Layout: windmill logo header, stats strip, New Game hero button, Games card (live + scheduled rows inline), 2×2 nav grid. Superseded feed layout replaced entirely.
- **Date:** 5/18/26
- **Status:** Superseded by CGAD-059

### CGAD-044 — Venmo handle stored on member doc, shown on ResultsPage
- **Decision:** Members enter their own Venmo handle in ProfilePage. On ResultsPage, a 💸 link appears next to any player who has one set.
- **Date:** 5/18/26
- **Status:** Final

### CGAD-045 — Starting Hole + numHoles stored in game settings
- **Decision:** Two new fields added to game settings: `startingHole` (integer 1–18, default 1) and `numHoles` (9 or 18, default 18). The hole sequence is computed in ScoreEntryPage and never stored.
- **Date:** 5/26/26
- **Status:** Final

### CGAD-046 — Per-Year Stats Buckets on Member Doc
- **Decision:** Member stats are stored as a nested object: `stats.all` holds lifetime aggregates; `stats[year]` (e.g. `stats.2026`) holds per-year aggregates. Both are updated atomically on every game save. Year is derived from `game.date.slice(0, 4)`. GamesPage stats strip reads from `stats.all`. LeaderboardPage reads from the selected year bucket or `stats.all` for All Time. Migration script (migrateStats.cjs) run 5/27/26 to migrate 16 existing members.
- **Date:** 5/27/26
- **Status:** Final

### CGAD-047 — Leaderboard as Dedicated Tab; 5 Tabs for All Users
- **Decision:** Leaderboard moved from a collapsible card in HistoryPage to a dedicated LeaderboardPage at `/leaderboard`. BottomTabBar is 5 tabs for all users: Games / History / Leaderboard / Profile / Info. Admin tab removed from BottomTabBar — admins access the Admin Panel via a button in ProfilePage.
- **Date:** 5/27/26
- **Status:** Superseded by CGAD-059 (tab layout; the dedicated Leaderboard page stands)

### CGAD-048 — HI Age Indicator: Color-Coded Badge at Game Creation
- **Decision:** `handicapUpdatedAt` Firestore Timestamp is written on every HI save (ProfilePage, useRoster addMember/updateMember) and read in NewGamePage and RosterPage. A color-coded HI Age badge appears between Handicap and Tees in the NewGamePage Players step: green = <15 days, amber = 15–30 days, red = 30+ days or never set. RosterPage shows an HI Updated column with the same coding, plus an "HI Age" sort option (oldest first). Bulk-imported members were backfilled using `createdAt` as a stand-in via backfillHandicapUpdatedAt.cjs (run 5/29/26).
- **Rationale:** No dependency on pro shop export schedule. Surfaces stale handicaps to the organizer at the moment they matter — game setup — and lets players self-correct via ProfilePage.
- **Date:** 5/29/26
- **Status:** Final

### CGAD-049 — Game Edit Access Restricted to Creator + Admins
- **Decision:** Only the game creator (`game.createdBy === user.uid`) or an admin (`isAdmin`) can access ScoreEntryPage in edit mode. All other authenticated users who navigate to `/games/:gameId` are automatically redirected to the read-only viewer at `/view/:gameId?token=:readOnlyToken` via a useEffect access gate in ScoreEntryPage.jsx.
- **Rationale:** Real-world usage pattern is one person runs the scoring session. No collaborative score entry needed in v1. Prevents accidental or unauthorized edits.
- **Alternatives considered:** Disabling inputs for non-creators (Option B) — rejected as more fragile and more code.
- **Date:** 6/10/26
- **Status:** Final

### CGAD-050 — Home Page: No Bottom Nav; Games Tab Renamed to Home
- **Decision:** The bottom tab bar is hidden on the home page (/games exact route). On all other pages the tab bar shows with "Games" renamed to "Home" (ti-home icon), pointing to /games. This gives the home page a clean full-screen layout while preserving tab navigation on every inner page.
- **Rationale:** The home page has its own 2×2 nav grid making the tab bar redundant and visually cluttered. All inner pages still need one-tap access back to home.
- **Alternatives considered:** Keeping the tab bar on home with a selected "Home" state — rejected as redundant with the nav grid.
- **Date:** 6/11/26
- **Status:** Superseded by CGAD-059

### CGAD-051 — GHIN Handicap Sync: Admin-Triggered with Weekly Reminder
- **Decision:** HI sync is admin-triggered (not fully automated). Admin clicks "Sync Handicaps" on home page, enters GHIN credentials in a modal, Cloud Function fetches HIs for all non-deactivated members. A scheduled Cloud Function emails tjunker9@gmail.com every Monday at 8 AM Central as a reminder. Credentials are never stored — passed at call time only.
- **Rationale:** No free GHIN account available for automation credentials. Admin-triggered avoids credential storage risk while keeping the flow to a single button tap. Weekly reminder preserves the "automatic feel" without the security tradeoff.
- **Alternatives considered:** Fully automated scheduled sync with stored credentials — rejected due to credential storage risk and no throwaway GHIN account available.
- **Date:** 6/18/26
- **Status:** Final

### CGAD-052 — NewGamePage Redesigned as 4-Step Wizard
- **Decision:** NewGamePage restructured from 3 steps (Players / Settings / Review) to 4 steps (Setup / Teams / Settings / Review). Setup consolidates course, date, players, tees, and HI confirmation onto one scrolling page. Teams is a new explicit step with player pool, PH display, and 2×2 slot grid. Settings and Review unchanged.
- **Rationale:** Player feedback — teams should be chosen after players are entered, not implied by slot order. Separating tees/HI confirmation from player selection improves clarity and reduces errors.
- **Date:** 6/19/26
- **Status:** Final

### CGAD-053 — Inline HI Editing with Immediate Write-Back
- **Decision:** In the Setup step, tapping a player's HI value turns it into an inline number input. On blur, value is validated (-10 to 54) and written immediately to the member's Firestore doc (`handicapIndex` + `handicapUpdatedAt`). Guest HI edits are local to the game only — no Firestore write.
- **Rationale:** HIs can change daily. Giving the game creator a fast in-context edit path avoids navigating away to RosterPage or ProfilePage.
- **Date:** 6/19/26
- **Status:** Final

### CGAD-054 — Per-Game GHIN Sync with Guest State Picker and Disambiguation
- **Decision:** "Update handicaps from GHIN" button in Setup step (visible when all 4 players filled) triggers a scoped `syncHandicaps` call with `memberIds` + `guestNames`. Roster members use cascading search (Tripoli+WI → WI). Guests use a single-state search — creator selects state per guest in the GHIN modal (full US state list, alphabetical, "All States" first). `parseGhinHI` treats "NH" and non-numeric values as null. Single result with null HI cascades to next level. Multiple results with different HIs return disambiguation candidates. Ambiguous entries route to `ambiguousEntries` (not `updates`) to prevent NaN. Guest writes apply to slot state only. Roster member writes go to Firestore. Full-roster `lastHiSync` summary not written for per-game syncs.
- **Rationale:** HIs change daily — weekly admin sync isn't enough for game day accuracy. Guest state picker solves the GHIN API limitation (no nationwide search) while keeping the UX simple.
- **Alternatives considered:** Multi-state cascade for guests — rejected as too slow and picks wrong matches. State picker with disambiguation is more accurate and user-controlled.
- **Date:** 6/19/26
- **Status:** Final

### CGAD-055 — Bulk Resend All Expired Invites
- **Decision:** Added a "Resend All Expired (N)" button to the Pending
  tab in RosterPage. It sequentially resends invites via the existing
  `sendInvite` callable to every pending member whose invite has expired,
  behind an inline confirm panel, with a live progress state and a final
  success/failure summary (failed names listed).
- **Rationale:** Manual one-at-a-time resending didn't scale once the
  first invite wave started expiring in bulk.
- **Alternatives considered:** A new dedicated bulk-resend Cloud
  Function — rejected as unnecessary; sequentially reusing the existing
  per-member `sendInvite` callable was simpler and avoided a new endpoint.
- **Date:** 7/23/26
- **Status:** Final

### CGAD-056 — Member Invite Decline/Opt-Out Flow
- **Decision:** Invite emails now include a one-click opt-out link (same
  tokenized pattern as the accept link), hitting a new public
  `declineInvite` Cloud Function. Declining sets `inviteStatus: 'skip'`
  (reusing the existing Not Active bucket) plus a new `declinedInvite:
  true` / `declinedAt` timestamp to distinguish opt-outs from
  admin-deactivated members. RosterPage shows a "Declined" badge in the
  Not Active tab and swaps the Reactivate button for "Move to To Invite"
  (a plain Firestore update, no Cloud Function) since declined members
  never had a Firebase Auth account to re-enable.
- **Rationale:** Members who don't want the app were getting re-invited
  repeatedly, especially now that bulk resend exists (CGAD-055). A
  one-click link avoids building inbound email-reply parsing
  infrastructure while still giving members a clear way to stop future
  invites.
- **Alternatives considered:** True email reply parsing — rejected as
  requiring new inbound email infrastructure (IMAP polling or a parsing
  service) and being fragile to reply-format variance. A dedicated new
  `inviteStatus` value for declined members — rejected in favor of
  reusing `'skip'` plus a boolean flag, keeping the Not Active tab as the
  single home for both cases.
- **Date:** 7/23/26
- **Status:** Final

### CGAD-057 — App Code Changes Go Through a Pull Request
- **Decision:** Changes to the app code are made on a branch and opened as a pull request for Tom to review before merging. Docs commits still go straight to `main`.
- **Rationale:** Tom reviews changes from the PR rather than from a prompt file, and `main` stays deployable.
- **Alternatives considered:** Committing app code straight to `main` (Master Protocol 5d default).
- **Date:** 12/21/26
- **Status:** Final

### CGAD-058 — Build Order: Redesign, Formats, Men's League, Multi-Club
- **Decision:** Redesign first, then new game formats, then Thursday Night Men's League, then multi-club. Multi-club should draw on an API that can supply scorecards for many clubs and courses.
- **Rationale:** The new look and one-screen scoring carry into every later format, so they come first.
- **Alternatives considered:** Men's League ahead of formats (the older SessionStarter order).
- **Date:** 12/21/26
- **Status:** Final

### CGAD-059 — Redesign: TNPL Layout, Forest Green and Gold, One-Screen Scoring
- **Decision:** Club Golf takes the TNPL app's overall look and navigation in its own colors, forest green and gold on a light background. Each hole is scored on one screen instead of the Crack / Prox / Scores / Result steps. The bottom tabs are Home, Games, New game, Leaderboard and Profile, shown on Home too; Info opens from the top of Home. On the scoring screen a gold Stroke badge sits beside the name and the net score has a gold outline, with no "Gross" label or "No stroke" text. The course is a drop-down with the home course first.
- **Rationale:** One familiar layout across both apps, with colors different enough that they aren't confused. Tom found one-screen scoring much better and a good base for other games.
- **Alternatives considered:** Keeping the dark theme and the four-step scoring flow.
- **Date:** 12/21/26
- **Status:** Final

### CGAD-060 — Extra Points Count on Top of a Basket
- **Decision:** Sandy, pully and manual points are added to a basket or casket. Basket plus the winners' own sandy is 13; casket plus one is 25; one for the other team nets 11.
- **Rationale:** Tom's ruling. The app was dropping the extra point. Clarifies CGAD-016 and CGAD-017.
- **Alternatives considered:** Basket as a flat 12 whatever else happens.
- **Date:** 12/21/26
- **Status:** Final

### CGAD-061 — Basket Needs All Four Points; a Net Birdie Can Complete It
- **Decision:** A basket needs individual low net, team low net, prox and the birdie point. When the birdie setting is "Net", a net birdie completes it. If the birdie is tied or lost there is no basket (5 points).
- **Rationale:** Tom's ruling on how the game is played.
- **Alternatives considered:** Gross birdies only for every setting.
- **Date:** 12/21/26
- **Status:** Final

### CGAD-062 — Never Show a Last Name Alone
- **Decision:** Player labels always carry at least a first initial.
- **Rationale:** Members share last names.
- **Alternatives considered:** Last names alone where space is tight.
- **Date:** 12/21/26
- **Status:** Final

### CGAD-063 — Guests See a Game Only From Its Direct Link
- **Decision:** Someone who isn't signed in can open one game from its shared link and nothing else. The public list of today's games (`/viewer`) is removed.
- **Rationale:** The public list exposed every game and its players.
- **Alternatives considered:** Keeping the public list.
- **Date:** 12/21/26
- **Status:** Final

### CGAD-064 — User Guide Is a Page in the App
- **Decision:** The guide moved from a static HTML file to `/guide`, in the new look, with a way back to Home. The old address redirects.
- **Rationale:** The static page looked out of place and was a dead end in the installed app.
- **Alternatives considered:** Restyling the static file.
- **Date:** 12/21/26
- **Status:** Final

### CGAD-065 — Course Data From GolfCourseAPI, With Admin Review
- **Decision:** An admin searches for a course, checks the imported scorecard and saves a copy. Manual entry stays as the fallback. The key stays on the server. Supersedes the "no course API" part of CGAD-036.
- **Rationale:** It had complete men's and women's tees for all three courses tested, and its terms allow keeping courses that users ask for.
- **Alternatives considered:** OpenGolfAPI (wrong data for two test courses), GolfAPI.io (price on request), GHIN (terms bar it), CSV template import.
- **Date:** 12/21/26
- **Status:** Final

### CGAD-066 — Strokes Follow Each Player's Own Tees; Mixed Pars Add a Stroke
- **Decision:** Each player uses the stroke index and par of the tees they play. Where tees have different pars, players on the higher-par tees get the difference as extra strokes (USGA Rule 6.2b(i)), and birdies count against the player's own par.
- **Rationale:** Men's and women's cards can differ in both par and stroke index. Tom chose "Add a stroke".
- **Alternatives considered:** One par and stroke index for everyone.
- **Date:** 12/21/26
- **Status:** Final

### CGAD-067 — Members Have a Home Course
- **Decision:** A member's home course is a saved course, or a typed name and state for another club. Blank means the club's own course. Only admins set it. A new game starts on the creator's home course when it is a saved one, and handicap lookup also searches the home state. Role is set after the member has joined.
- **Rationale:** Some members play their golf elsewhere, which matters for course choice and for finding their handicap.
- **Alternatives considered:** Name and handicap only on the Add member form.
- **Date:** 12/22/26
- **Status:** Final

### CGAD-068 — Member Management Functions Are Admin-Only on the Server
- **Decision:** Inviting, deleting, deactivating and reactivating members check for an admin role inside the Cloud Function, through one shared check. Course lookup uses the same check.
- **Rationale:** Hiding a button isn't protection; any signed-in member could have called these.
- **Alternatives considered:** Relying on the screens being admin-only.
- **Date:** 12/22/26
- **Status:** Final

### CGAD-069 — An Unclear House Rule Becomes an Option
- **Decision:** When a game's rule isn't certain, the game gets a setting for it instead of one fixed rule.
- **Rationale:** Clubs and groups play the same game differently.
- **Alternatives considered:** Fixing one rule per game.
- **Date:** 12/24/26
- **Status:** Final

### CGAD-070 — Favorite Games and the TNML Tag
- **Decision:** Members mark favorite games on Profile. New game lists only the favorites, plus a drop-down of all games. Men's League games carry a tag so they stand out.
- **Rationale:** The list of games grew too long to scroll.
- **Alternatives considered:** Showing every game every time.
- **Date:** 12/24/26
- **Status:** Final

### CGAD-071 — Four Side Games
- **Decision:** Birdie pool, low round, closest to the pin and junk can run beside the main game.
- **Rationale:** Tom approved these four. Follows CGAD-031.
- **Alternatives considered:** Longest drive, side Nassau and snake were left for later.
- **Date:** 12/24/26
- **Status:** Final

### CGAD-072 — Men's League Teams Are Uploaded per Year
- **Decision:** An admin uploads the year's teams from an Excel or CSV file and checks the matches before saving. Teams are stored per season in `leagueTeams/{season}`, not on the member doc.
- **Rationale:** Teams change every year and editing members one at a time doesn't scale. Tom asked for the yearly upload; the storage design is Claude's.
- **Alternatives considered:** A `leagues/{leagueId}/roster` structure (CGAD-035); overwriting `tnmlTeam` each year.
- **Date:** 12/24/26
- **Status:** Final

### CGAD-073 — Group Leaderboard: an Event Holds Ordinary Games
- **Decision:** Games for several groups share an event holding the name, date, course, game and rules. Each group is an ordinary game with its own scorer. The leaderboard is worked out live from the scores and never stored.
- **Rationale:** Every group keeps the same scoring screen, and there is no second copy of the scores to drift.
- **Alternatives considered:** One large game doc for all groups; a stored leaderboard.
- **Date:** 12/24/26
- **Status:** Final (Claude's design, merged with Tom's approval)

### CGAD-074 — Every Game Is Explained in Info
- **Decision:** Info explains each game from a drop-down, in the style of the 6-Point explanation. Each new game is added as it is built.
- **Rationale:** Members need the rules where they play.
- **Alternatives considered:** Explaining games only in the user guide.
- **Date:** 12/24/26
- **Status:** Final

### CGAD-075 — Dice Game Rules
- **Decision:** Two against two. The team with the lower net score rolls for points, better ball by default. A tied hole scores nothing. A pair earns only one more roll. Snake eyes gives the other team the roll. Roll on screen or type the total.
- **Rationale:** Tom's rules.
- **Alternatives considered:** Unlimited extra rolls for pairs.
- **Date:** 12/24/26
- **Status:** Final

### CGAD-076 — Starting Settings for the New Games
- **Decision:** Claude picked these defaults and Tom has not confirmed them as house rules. All are options on the game unless noted. **Nassau:** press offered at 2 down. **Vegas:** a gross birdie flips the other team's number; 10 or more goes first. **Skins:** net, ties carry over, no backing up. **Best ball pairs:** 90%. **Stableford:** 1/2/3/5 points at 95%. **Best Balls:** 1-2-3 by par at 90%. **Stroke Play and 4-Club:** 95% with a net double bogey cap; 4-Club is nine holes. **Field skins:** net, ties don't carry. **Field Vegas:** lowest total, no flip, 100%. **Shamble:** both nets at 75%, three drives each, no penalty. **Alternate Shot:** half of both handicaps. **Chapman:** 60/40. **Birdie pool:** gross, eagles double. **Low round:** net. **Closest to the pin:** par 3s, carries over. **Junk:** sandy and pully. **Dice:** points rolled before snake eyes are kept, and snake eyes can pass the roll back.
- **Rationale:** Each game needed a starting point; common practice or USGA allowances were used where they exist.
- **Alternatives considered:** Holding every game until each rule was settled.
- **Date:** 12/24/26
- **Status:** Working defaults, open to change

### CGAD-077 — Firestore Rules Are Per Document and Deny by Default
- **Decision:** Anything not named in `firestore.rules` is refused. A game can be changed by its creator, its scorer or an admin, or by any member while it is only scheduled. Members can change only their own listed fields. The member who starts a saved game becomes its scorer. Extends CGAD-049.
- **Rationale:** The old catch-all rule let any signed-in member write almost anything.
- **Alternatives considered:** Keeping the catch-all and relying on the screens.
- **Date:** 12/21/26
- **Status:** Final (Claude's design, merged with Tom's approval)

### CGAD-078 — Scoring Carries On Without Signal
- **Decision:** A save waits briefly for the server, then scoring moves on and shows "Waiting for signal" until it goes through. Totals are recounted from the saved holes each time.
- **Rationale:** Saves never finish while the phone is offline, which froze scoring.
- **Alternatives considered:** Blocking until each save is confirmed.
- **Date:** 12/21/26
- **Status:** Final (Claude's design, merged with Tom's approval)

---

## Decision ID Sequence
Next available ID: **CGAD-079**
