# BestMethods.md — Club Golf Platform
**Hard-won lessons from UP Golf and Club Golf v1. Apply before writing any new code.**

---

## How to Use This Document
Before starting any new feature or phase, read the relevant section here first.
These are not suggestions — they are proven fixes to real bugs that cost hours to track down.

---

## 1. PWA & Build

Workspace-wide PWA/build rules (`--legacy-peer-deps`, `injectManifest` +
iife, OneDrive, PowerShell `&&`, `no-cache`/immutable caching, VAPID keys,
PWA icon specs, `user-scalable=no`, `window.confirm()` in standalone) live
in Master Protocol Sections 7 and 9 — not re-copied here.

| Rule | Detail |
|------|--------|
| `<main id="root">` in `index.html` | Satisfies ARIA landmark requirement — Lighthouse Accessibility |
| Form fields at least 16px | iPhones zoom the page when a smaller field gets focus |

---

## 2. Firebase & Firestore

Workspace-wide Firebase/Firestore rules (`firestorePaths.js`,
`constants.js`, `persistentLocalCache`/deprecated `enableIndexedDbPersistence`,
offline cold-start, Cloud Function "Allow public access", `functions/.env`)
live in Master Protocol Section 8 — not re-copied here.

| Rule | Detail |
|------|--------|
| `onSnapshot` for real-time reads; `setDoc/merge` for writes | Standard pattern across both apps — don't mix `getDocs` into real-time flows |
| Firestore composite index | Create in Firebase console when query combines `where` + `orderBy` on different fields |
| Member doc IDs are NOT Firebase Auth UIDs | ID is auto-generated. Firebase Auth UID stored as `uid` field. Never assume they match |
| `includeMetadataChanges: true` on critical snapshots | Prevents stale cached status on app reopen |
| `httpsCallable` has TWO timeout ceilings, not one | The client SDK defaults to a ~70s timeout independent of the Cloud Function's own `timeoutSeconds` config. Raising the server-side timeout alone does not fix a client-perceived timeout — pass `{ timeout: Xms }` explicitly on the client `httpsCallable(...)` call to match the server value |
| Route all outbound link domains through one constant | e.g. `APP_BASE_URL` in `functions/index.js`. A prior "fix" (CGI-077) updated an email's logo image src but not the actual CTA link, because the two were separate literals — the bug went undetected for months. One shared constant makes that class of drift impossible |
| Firestore writes never settle while offline | `await setDoc(...)` hangs without signal. Use `settleOrQueue` in `queuedWrite.js` for anything on the scoring path |
| Deploy rules before or with hosting | New screens fail with permission errors if their rules aren't live yet |
| Cloud Functions must check the admin role | Being signed in isn't enough. Use `functions/requireAdmin.js` |
| Emulators and Java | firebase-tools 13 and 14 run on Java 21; the newest needs Java 25 |
| Preview channels use live data | A test round with real members counts in their stats. Use guests, then Exit > Discard Round before finishing |

---

## 3. Authentication

| Rule | Detail |
|------|--------|
| `displayName` fallback is `''` not `user?.email` | Using email causes displayName flash on load — shows email address briefly |
| `lastLoginAt: serverTimestamp()` on every login | Written in `useAuth.jsx` — enables "X players activated" admin tracking |
| Invite flow: admin pre-creates, member claims | Never allow open self-registration — use tokenized email invite links |
| Token is single-use, 7-day expiry | Longer = security risk, shorter = frustrating |
| `deleteMember` Cloud Function removes BOTH Firestore doc AND Auth account | Deleting only the Firestore doc leaves orphaned Auth accounts that can't be recreated |
| After `claimInvite`: auto sign-in and redirect to `/games` | Don't make the user log in manually after claiming their invite |

---

## 4. Score Entry & Game State

| Rule | Detail |
|------|--------|
| Three-state model: Scheduled → Scoring → Locked | Always write `isLocked` and `scoringOpen` TOGETHER — never one without the other |
| Sequential enforcement on state transitions | Scoring requires previous round ≥ Scoring; Locked requires previous round Locked |
| `Enter Scores` button requires BOTH `!isLocked AND scoringOpen` | Not just `!isLocked` — this was a real bug in UP Golf |
| `myFoursomeComplete` driven by `isLocked` only | NOT `completedAt` — `completedAt` is for "submitted" state, lock is for "complete" |
| `myScoresSubmitted` requires BOTH `completedAt != null` AND score doc exists | Dual condition prevents showing submitted state after score wipe |
| Game Complete is manual admin action | Never auto-advance to complete on final lock — gives admin control over when results appear |
| Winnings/results gated on round lock | Never show live winnings mid-round — only after organizer locks |
| `FORMAT_LABELS` from constants, never hardcoded in STATUS_CONFIG | Prevents format text drift when formats change |
| Score entry UI: one thumb operation | All tap targets reachable with thumb, minimum 44px touch targets |
| `position: sticky` unreliable in flex overflow containers | Use `position: fixed` for headers in scroll containers |
| Fixed header height: `ResizeObserver` + `el.offsetHeight` | NOT `contentRect.height` — causes layout bugs. Add `paddingTop: headerHeight + 10` to scrollable container |
| Resume hole on reload | Initialize `currentHole` to `null`, detect first unplayed hole on load — don't default to hole 1 |
| Default score to hole par | Never hardcode default gross score — always use `hole.par` fallback |

---

## 5. Scoring Engine Rules

| Rule | Detail |
|------|--------|
| Net score = gross - strokesReceived | Always call `strokesReceived` in `handicapCalc.js`. It handles more than 18 strokes and plus handicaps, which the old "1 if stroke index <= handicap" rule did not |
| `holes[n].scores[playerId]` is `{ gross, net }` object | NOT a plain number — always destructure |
| Stats update: always pass `{ ...game, totals: newTotals }` | Stale `game.totals` snapshot causes hole 18 points to be missing from stats |
| `(raw + bonus) × multiplier = total` | Bonus points are additive BEFORE the multiplier — not after |
| Birdie point: gross beats net at same score | Eagle beats birdie; lower score wins; true tie cancels |
| Basket check uses gross-only birdie pass | Separate from net birdie calc — prevents basket/casket failing in `net_no_basket` mode |
| Stats are non-blocking | `updateMemberStats` should never block the score save flow |
| Guest players: skip stats | Only write stats for players with a `memberId` |
| `scoringOpen` field: always write with `isLocked` | `updateDoc(roundRef, { isLocked: x, scoringOpen: y })` — atomic write |
| Stats are NESTED on the member doc | 6-Point at `stats.all` and `stats[year]`; other games at `stats.formats[gameType]`. Never `stats.gamesPlayed` |
| Recount totals from the saved holes | Adding to a running total goes wrong when a hole is saved twice or replayed after being offline |
| Use each player's own tees | Stroke index and par can both differ between tees on the same hole |
| Changing a game means changing its explanation | Update `src/utils/gameRules.js` too. Info and the guide both read it, and a test fails if a game has none |

---

## 6. Leaderboard & Results

| Rule | Detail |
|------|--------|
| Leaderboard sorts by score-to-par, not raw gross | Raw gross is misleading — always show +/- against par played |
| Tiebreaker check uses `.some()` not `.every()` | 3-way ties need ANY shared score to trigger display — `.every()` misses them |
| `scrambleResults` must be declared before `r3Leaderboard` in `useLeaderboard.js` | Wrong order = ReferenceError — JavaScript hoisting does not help here |
| `r3Leaderboard` derived from `scrambleResults` | Not sorted independently — ensures Leaderboard and MoneyScreen always match |
| Default tab to active round: use `hasDefaulted` ref pattern | Fires once only on load — doesn't override user tab changes mid-session |
| Tiebreaker scores shown for ALL tied entries | Not just the winner — show `Back 9 Score: X` / `Last 3 Holes Score: X` for every tied row |
| Match status: always "Up X", never "Down X" | Show the leader's perspective from the trailing team's angle is confusing |
| "Thru X" indicator on live match cards | Compute as max `thru` across all four players in the group |

---

## 7. Multi-Tenant Architecture

| Rule | Detail |
|------|--------|
| All data under `clubs/{clubId}/` — no global collections | Isolation is the entire multi-tenant model |
| `clubId` must travel through invite links explicitly | Don't rely on localStorage for new device first-logins |
| `clubs/{clubId}/profile` is the source of truth for club name/branding | Never hardcode club name in the app — always read from profile doc |
| `clubs/{clubId}/roles/{uid}` for role checks | `isAdmin()` uses `get()` lookup — keep roles collection separate from member docs |
| Member doc write rules: admin-only | Exception: members can write their own `favorites`, `handicapIndex`, `defaultTees`, `venmoHandle` |
| Document ID prefixes for sub-entities | e.g. `G` prefix for foursomes, `M` for matches — prevents ID collisions when multiple entity types share a collection |

---

## 8. UX Patterns That Worked

| Pattern | Detail |
|---------|--------|
| Game Day Card on home screen | Single card with all game-day info — player shouldn't need to navigate to find their game |
| Three-state Dashboard (Scheduled / Scoring / Locked) | Players always know exactly where they stand in the round lifecycle |
| Orientation-driven scorecard | Landscape = traditional scorecard, Portrait = points view. Zero UI, natural gesture |
| Favorites in player picker | Top section of modal with gold star — saves game creation time for regular groups |
| Collapsible leaderboard card | Collapsed by default in History — keeps primary content (game list) front and center |
| Player history per format type | The stat that matters: "my record at this game" — not aggregate points |
| All/Mine toggle on History | Simple filter that makes personal history immediate |
| Inline confirmation for destructive actions | Panel with "← Go Back / Confirm ✓" — no `window.confirm()` |
| `completedAt` on foursome doc | Lightweight signal that players finished — doesn't require admin lock |
| "Complete Round" button with summary | Shows per-player gross + to-par before confirming — players verify before submitting |
| Single scrolling feed over tabs | GamesPage: no tabs — Active → Upcoming → Last Round in one scroll. Tabs hide information. |
| Stats strip on landing page | Player's own W/L/pts diff always visible — instant context without navigating |
| FAB for primary action | Floating "+ New Game" button bottom-right — thumb-accessible, doesn't consume header space |

---

## 9. Things That Were Harder Than Expected

| Area | Why It Was Hard | Mitigation |
|------|----------------|------------|
| Push notifications | FCM token accumulation, duplicate delivery, iOS foreground suppression, compat SDK conflicts | Defer to later phase. Use native SW `push` event only. Replace token array, never append |
| Chat scroll | Images load after initial render — naive `useEffect` on messages fails | `setTimeout(0)` + `img.addEventListener('load', scrollToBottom)` |
| Offline cold-start | `await loadProfile()` never resolves when Firestore is offline | `setLoading(false)` must be outside the await |
| Firestore path drift | Inline refs accumulate across components and then break silently when paths change | `firestorePaths.js` from day one — enforce strictly |
| Stats on hole 18 | Stale game snapshot passed to stats update — hole 18 points always missing | Always pass `{ ...game, totals: newTotals }` |
| Scorecard in PWA landscape | iOS safe area, fixed positioning, viewport scaling all interact badly | `position: fixed` + all four safe-area insets inline |
| Status drift in admin | `outing.status` and round lock states got out of sync | Status derived from lock chain, never set manually |
| iOS date input in flex container | WebKit native date rendering ignores flex width constraints — overflows container | Add `-webkit-appearance: none; appearance: none` to input AND `min-width: 0` to parent flex div |
| Roster horizontal scroll | Layered overflow containers conflict — inner scroll ignored by outer | Use dedicated `roster-table-scroll` wrapper div with its own `overflow-x: auto`; remove overflow-x from outer container; add `page-container--wide` to remove max-width cap |
| Clipboard API in PWA | `navigator.clipboard` undefined in some browser/PWA contexts (Edge tracking prevention) | Always guard with `navigator.clipboard?.writeText` and fall back to `textarea + execCommand('copy')` |

---

## 10. Document & Session Workflow

| Rule | Detail |
|------|--------|
| Fetch the docs at session start | See SessionStarter.md, Session Workflow |
| App code goes through a pull request | CGAD-057. Docs go straight to `main` |
| Upload relevant files when debugging logic bugs | Don't guess at root causes for data-critical fixes |
| Keep member exports out of both repos | They hold personal details |
| Update all docs at session end | SessionStarter is the most critical — it's the only context that carries forward |
| TimeLog: update at session end | Duration + one-sentence summary — invaluable for estimating future phases |
| When a "resolved" issue references a URL/domain change | Verify every link in the affected template independently, not just the one that was visibly tested — a commit message can accurately describe intent while the diff only partially executes it (CGI-096) |
| Next available IDs | Read them from the end of DecisionLog.md and IssuesTracker.md |

---

*Last updated: 2026-12-24 — Session 36 complete*
