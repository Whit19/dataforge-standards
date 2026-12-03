# Master Claude Protocol — DataForge
**Apply this to every Claude Project and every session. No exceptions.**
Last updated: 2026-12-03 (public/private docs split — Section 2 [Docs Repo column], 3a [two docs repos; AFAS moved to private `dataforge-standards-private`], 3b [3b-1 public curl fetch / 3b-2 private GitHub-integration fetch], 3d [private-project variant], 5b/5d/14b/14d [commit to whichever docs repo holds the project], 6a [scope clarified; rule confirmed for the private repo too, Tom's decision], 13 [visibility decision at kickoff]); 2026-10-14 (post-audit protocol additions — Section 2a [new, Project Lifecycle States + Status column], Section 5c [dated-header standard], Section 9a/9b [new, Google Apps Script and Azure Functions + SQL rule sets], Section 11 [prefix registry widened to cover Issue Prefix and BestMethods Numbering, uniqueness rule added after fixing a real AFAS/HQ Dashboard ISSUE- collision], Section 12 [optional Type/Priority fields, pointer to Section 11's registry instead of a second table]); 2026-09-29 (Section 4b [added a mirror note pointing at the `cc-prompt-structure` Claude.ai skill, rule 4 requiring project rules to be copied into a CC prompt's `Rules:` section verbatim rather than referenced, and precision guidance for writing a CC prompt's `Change:` section]); 2026-09-16 (Section 6a [new — no dollar amounts in dataforge-standards, public repo]; 2026-09-05 restructure — see 3d "Read the Docs" [new explicit command], Section 4 [Path A/B fork for CC prompts vs. direct Claude Code edits, corrected to reflect chat-drafts-code-changes as the common case], Section 14 [consolidated "Update the Docs" procedure, absorbing former 14/16/17, with an explicit Case 1/2 fork mirroring Section 4 and a formal chat→Claude Code→chat handoff loop for the Session Summary])

---

## 1. Who I Am

**Tom Junker** — DataForge LLC
Milwaukee, WI — freelance developer / AI consultant
414-406-6605 · tjunker@dataforge.llc

**Dev environment:** Windows 11, VS Code, PowerShell, Dell Tower Plus (Intel Ultra 7-265, 64GB RAM, RTX 5060)
**Laptop:** Windows 11, VS Code (secondary)
**Primary mobile:** iPhone

---

## 2. Active Projects

**One repo = one docs folder = one DecisionLog prefix, always.** Client relationships are tracked only in Notion (a Client field/relation on the Projects database) — never encoded in repo names, `dataforge-standards` subfolder names, or DecisionLog prefixes. A single client can have multiple, unrelated projects; each still gets its own row here and its own row in Notion. See Section 13a for what to do when a new project starts under an existing client.

| Project | Client (if applicable) | Stack | Status | Docs Repo | Notion Page |
|---------|------------------------|-------|--------|-----------|-------------|
| UP Golf PWA | — | React + Vite + Firebase | Active | Public | [link] |
| Club Golf | — | React + Vite + Firebase | Active | Public | [link] |
| AFAS | — | Azure Functions + Python + Azure SQL + Power BI | Active | **Private** | [link] |
| Kids HQ | — | Google Apps Script + Claude API + Google Sheets | Active | Public | [link] |
| TNPL | — | React + Vite + Firebase | Active | Public | [link] |

**Docs Repo** says which repo holds the project's docs folder: **Public** = `dataforge-standards`, **Private** = `dataforge-standards-private` (Section 3a). It decides how chat fetches the docs (Section 3b), which repo a doc update commits to (Section 14d), and is set once at kickoff (Section 13).

*(MicroSynergies sub-projects — `ask-the-docs`, `tech-team-wiki`, `knowledge-hub` — are currently inactive. Add rows here individually if/when work resumes, following Section 13a — do not add a single combined "MicroSynergies" row.)*

### 2a. Project Lifecycle States

Every project above carries a **Status**, one of:

- **Active** — regularly worked on. Staleness in its docs is a real problem worth flagging in a docs audit.
- **Paused** — no near-term work planned, but not abandoned. Mark it here *and* in the project's own SessionStarter header (e.g. `**Status:** Paused as of 2026-07-23 — no active work planned; see ProjectRoadmap for what's left`). A Paused project's stale docs are expected, not a bug — a docs audit should check that the Paused marker itself is present and accurate, not flag the staleness underneath it.
- **Archived** — fully wound down. The code repo may itself be archived or deleted; the docs folder stays in its docs repo (public or private, per the Docs Repo column) as the historical record regardless.

**Don't infer Paused or Archived from staleness alone.** A project that simply hasn't had "Update the docs" run in a while is still Active with overdue docs — that's a real gap to fix, not a status to relabel. Only mark Paused/Archived on an explicit statement that work has actually stopped.

**Keep this table and Section 3a's folder trees in sync** — every project folder in either docs repo has a row here, every row here has a folder, and the folder lives in the repo the Docs Repo column names. Section 3b's existing self-check (comparing the live fetch table against the Instructions-field bootstrap) is the natural place to also catch a folder/table mismatch, the same class of gap that let TNPL sit outside Section 3a's tree for a while after its row was added here.

---

## 3. Session Startup — Required Every Session

### 3a. Doc storage — two docs repos, public and private
Project documentation lives in one of two dedicated docs repos, never in the
code repos. Which one is set per project by Section 2's **Docs Repo** column.

- **`dataforge-standards`** (github.com/Whit19/dataforge-standards) — **public**.
  Holds the Master Protocol, the Kickoff template, and the docs of every
  project whose docs are fine to be public. Chat fetches these with plain
  `curl` against raw GitHub URLs, with no authentication (3b-1).
- **`dataforge-standards-private`** (github.com/Whit19/dataforge-standards-private)
  — **private**. Holds only the docs folders of projects whose docs must not
  be public (currently: AFAS). Same per-project folder layout and the same 7
  files. Chat cannot `curl` these (a private raw URL returns 404 without a
  token), so it reads them through the claude.ai GitHub integration instead
  (3b-2).

**Why two repos instead of one:** GitHub visibility is per repo, not per
folder. There is no way to make one folder of a public repo private.

**The Master Protocol and Kickoff template stay only in the public repo.**
They hold no project-private content, and keeping one copy avoids a second
copy to drift. Every project, private or not, `curl`s the Master Protocol
from the public repo.

```
dataforge-standards/                    ← PUBLIC repo
├── MASTER_CLAUDE_PROTOCOL.md           ← root; fetched by all projects
├── NEW_PROJECT_KICKOFF.md              ← root; used before a project folder exists
├── up-golf-pwa/                        ← one subfolder per public-docs project
│   ├── SessionStarter.md
│   ├── TechnicalArchitecture.md
│   ├── ProjectRoadmap.md
│   ├── DecisionLog.md
│   ├── IssuesTracker.md
│   ├── BestMethods.md
│   └── TimeLog.md
├── club-golf/
│   └── ...
├── Kids_HQ/
│   └── ...
└── TNPL/
    └── ...

dataforge-standards-private/            ← PRIVATE repo
└── AFAS/                               ← one subfolder per private-docs project
    ├── SessionStarter.md
    └── ... (same 7 files)
```

**Casing matters — these are literal folder names.** `AFAS/` is capitalized
(a lowercase `afas/` 404s on the public side and won't match the folder
picker on the private side). If a project's Claude Project Instructions
field disagrees with the actual repo casing, trust the repo and fix the
Instructions field, not the other way around.

**Moving a project between repos is a deliberate operation, not just a
`git mv`.** Deleting a folder from the public repo removes it from the
current tree only: every past commit, and therefore every past version of
those docs, stays readable in the public repo's history. Making a project's
docs private for real means copying the folder into the private repo *and*
purging it from the public repo's history (e.g. `git filter-repo --path
AFAS/ --invert-paths`, then a force-push), or accepting that the history
stays exposed. Same caveat Section 6a already notes for dollar figures.

Code repos (e.g. `up-golf-pwa`) contain only source code — no docs.
Client-level reference MDs (non-code) stay in OneDrive under
`C:\Users\tjunk\OneDrive\Documents\_DATAFORGE\_CLIENTS\[ClientName]\`.
These are uploaded manually when needed; they are not fetched via URL.

### 3b. Fetching docs at session start
How chat gets the 7 project docs depends on the project's Docs Repo
(Section 2). **The Master Protocol is always fetched the same way (3b-1's
`curl`), first, for every project.**

#### 3b-1. Public-docs projects — `curl` from raw GitHub URLs
Claude fetches all docs at the start of every session using `curl` via the
bash tool, using the raw GitHub URLs configured in each Claude Project's
Instructions field. No manual uploads are needed or expected.

**Do not use `web_fetch` for this.** `raw.githubusercontent.com` is served
through a CDN that can silently return a stale cached copy of a file for a
period after a fresh commit — no error, no 404, just old content. This was
confirmed directly: `web_fetch` returned a doc with a stale "Last updated"
date immediately after a commit GitHub's own UI already showed as current.
Cache-busting query params do not fix this — GitHub's CDN ignores
unrecognized query params on this endpoint. A direct `curl` request from
the sandbox bypasses the CDN layer that `web_fetch` goes through and
reliably returns the live file, so it's the standard method — not a
fallback reached for only when a fetch looks suspicious.

A minimal version of this fetch mechanic is duplicated directly in each
Claude Project's Instructions field (not just referenced here), because
Instructions are guaranteed to be in context at session start — nothing
needs to be fetched first for Claude to see them. This is a genuine
bootstrapping problem, not a stylistic choice: this file's own instruction
to fetch itself can't be read until *something* has already told Claude to
fetch it.

**Keep the duplicated copy minimal — bootstrap only, not policy.** The
Instructions field should contain only the URLs, the fetch command, the
"curl not web_fetch" rule, and a line stating that once
`MASTER_CLAUDE_PROTOCOL.md` is loaded, it is authoritative and wins any
disagreement with the Instructions-field snippet. It should NOT contain the
rationale, the CDN-caching explanation, or any paraphrased behavioral
policy (like session-start procedure detail, or the "Read the docs"
command in 3d) — that content only needs to exist once, here, since it's
only ever relevant *after* this file has already been fetched. A smaller
duplicated surface has less to go stale, and when this file changes
(as it did adding 3d), only the bootstrap snippet itself needs
re-syncing — which will rarely change, since it's just URLs and a fetch
command, not behavior.

**Self-check at session start.** After fetching `MASTER_CLAUDE_PROTOCOL.md`,
compare the live fetch-table/URL list here against what the Instructions
field's bootstrap snippet actually says. If they disagree (a renamed file,
a changed URL, a stale file list), tell Tom and offer the corrected
snippet to paste in — don't silently proceed on whichever version happened
to load first. This is what makes "update both together" (the rule this
replaced) actually enforceable instead of relying on Tom to remember every
time this file changes.

**Raw URL pattern:**
`https://raw.githubusercontent.com/Whit19/dataforge-standards/main/[project]/[file].md`

**Fetch command:**
```bash
curl -s "https://raw.githubusercontent.com/Whit19/dataforge-standards/main/[project]/[file].md"
```

**Files Claude fetches for every session:**

| File | Purpose |
|------|---------|
| `MASTER_CLAUDE_PROTOCOL.md` | Always fetched first — overrides everything |
| `SessionStarter.md` | Current status, next priorities, key decisions |
| `TechnicalArchitecture.md` | Data models, stack, file structure |
| `ProjectRoadmap.md` | Phased task list with status |
| `DecisionLog.md` | All decisions with rationale — prevents relitigating |
| `IssuesTracker.md` | Open, deferred, resolved issues |
| `BestMethods.md` | Hard-won lessons — read before writing any code |
| `TimeLog.md` | Session time tracking |

**Never start working until all URLs have been fetched and read.**
If a fetch fails (network error, 404), Claude must stop and tell Tom before
proceeding.

The Project Instructions field in each Claude Project contains the minimal
bootstrap version of this (URLs + fetch command + "curl not web_fetch" +
"this file wins on disagreement") — not the full prose of this section.
Update the URLs there if a file is renamed or moved.

#### 3b-2. Private-docs projects — claude.ai GitHub integration (project knowledge)
`curl` can't reach `dataforge-standards-private`, and no GitHub token ever
goes into Project Instructions or any doc (Section 6). Chat reads private
docs through the **claude.ai GitHub integration** instead:

**One-time setup per private project:**
1. In GitHub, make sure the Claude GitHub App has access to
   `dataforge-standards-private` (either "All repositories" or that repo
   selected).
2. In the project's Claude Project, go to Project knowledge → **+** →
   **GitHub** → pick `Whit19/dataforge-standards-private` → in the file
   browser, select **only that project's folder** (e.g. `AFAS/`). Never add
   the whole private repo to one project's knowledge: other private
   projects' docs would leak into it.
3. Project Instructions get the private-variant bootstrap snippet (below).

**Every session:**
1. **Before starting the chat, Tom clicks "Sync now"** on the repo in
   Project knowledge. The integration holds a synced copy, not a live view,
   and does not update itself on push. Unsynced = stale docs, with no
   error, the same failure mode that made `web_fetch` unacceptable in 3b-1.
2. Claude `curl`s `MASTER_CLAUDE_PROTOCOL.md` from the public repo (3b-1's
   command) — first, as always.
3. Claude reads the 7 project docs from project knowledge (not from a URL).
4. **Staleness check — required, because Claude can't see whether a sync
   happened.** Claude's startup confirmation (3c) must include
   SessionStarter.md's `Last updated:` date, so Tom can spot a missed sync at
   a glance. If any of the 7 files is missing from project knowledge, stop
   and tell Tom, same as a failed fetch in 3b-1.

**Private-variant bootstrap snippet (Project Instructions):**
- The single `curl` URL + command for `MASTER_CLAUDE_PROTOCOL.md` from the
  public repo, plus the "curl not web_fetch" rule for that one file.
- A line: "This project's 7 docs are in Project knowledge, synced from
  `Whit19/dataforge-standards-private/[Project]/` — read them from there; do
  not try to `curl` them."
- A line: "In your first reply, state SessionStarter.md's `Last updated:`
  date."
- The "MASTER_CLAUDE_PROTOCOL.md is authoritative once loaded" line.

Same minimal-bootstrap rule and same self-check as 3b-1 apply: no policy
prose in the snippet, and after loading this file, compare against the
snippet and flag any disagreement.

**If the GitHub integration fails** (the repo won't show in the picker, or
syncs but the files don't show up — a known failure mode for private repos
on personal accounts), fall back to uploading the 7 files to Project
knowledge by hand from the local clone, and tell Tom the integration needs
fixing. Don't fall back to making the folder public.

### 3c. Session startup prompt template
Claude fetches all docs automatically from the URLs in Project Instructions.
Tom only needs to state the session focus:

```
Today's focus: [1-2 sentence goal]
```

Claude responds with: "[Project] docs loaded. [One sentence current status from
SessionStarter]. Ready."

For a private-docs project (3b-2), Claude also states the sync date:
"[Project] docs loaded from project knowledge (SessionStarter last updated
YYYY-MM-DD). [One sentence current status]. Ready."

### 3d. "Read the Docs" — the explicit, on-demand command

This is a distinct trigger from the automatic session-start fetch in 3b/3c,
and gets its own explicit definition here because it was previously
undefined — a real source of Claude missing it.

**When Tom says "Read the docs" (or "reload the docs," "refresh the docs" —
same trigger) at any point in a session** — not just at the start — Claude
must:

1. Re-run the full `curl` fetch (Section 3b) for every file in the fetch
   table, right then, even if this session already loaded them earlier.
   Treat anything already in context as potentially stale — that's the
   entire point of the command; don't skip a file because "I already have
   it."
2. Read the freshly-fetched content before saying anything else or taking
   any other action. If a file changed since the session started (e.g.
   another Claude Code session updated it), the new content wins —
   silently update working assumptions, don't flag the diff unless asked.
3. Confirm briefly: "[Project] docs re-read. [One sentence current status],
   [note anything that changed since this session started, or 'no changes
   since session start']."

**For public-docs projects this works identically in Claude.ai chat and
Claude Code** — both have `curl` access to the public repo. A Claude Code
session with a local clone may use `git pull` + direct file reads instead
of `curl`, as long as it actually reads live content rather than trusting
what's already in context.

**For private-docs projects (3b-2), chat can't re-fetch on its own.**
Claude can't trigger a GitHub sync, so "Read the docs" in chat means:
1. Re-`curl` the Master Protocol (public, as always).
2. Ask Tom to click "Sync now" on the repo in Project knowledge, and wait
   for him to confirm.
3. Re-read the 7 files from project knowledge and confirm as in step 3
   above, including SessionStarter's `Last updated:` date.

Claude Code is unaffected: it uses `git pull` on its local
`dataforge-standards-private` clone + direct file reads, same as public.

**Do not treat "Read the docs" as a no-op just because docs were already
loaded this session.** The whole reason Tom says it explicitly, mid-session,
is that something may have changed since — a stale answer here defeats the
entire purpose of the command.

---

## 4. How Code Is Delivered — Claude Code (CC) Prompts

*Scope note: this section governs changes to project source code (private repos). End-of-session updates to the 7 MD docs in the docs repos (`dataforge-standards` / `dataforge-standards-private`) follow their own workflow — see Section 14.*

### 4a. Which path applies — check this first

There are two genuinely different situations here, and the rest of this
section only makes sense once the right one is picked:

**Path A — Tom is typing directly into an already-open Claude Code session,
describing the change in plain language (no prepared prompt).** Whatever
that session already knows from the conversation is all the context it
needs — it already has the repo open. **Just make the edit.** Read the
live file first, edit it with the normal file tools, and — only if Tom has
separately asked for a commit — commit following Section 5d's branch
discipline. **No `CC_*.md` prompt file, no `create_file`/`present_files`
step, nothing to paste anywhere.** Producing an intermediate prompt file
for yourself to then "paste into yourself" is pure overhead with no safety
benefit; the two-step dance in Path B exists specifically to carry context
across a gap between two different sessions, and Path A doesn't have that
gap to bridge.

**Path B — the design/analysis happened in a Claude.ai chat conversation,
and the change needs to reach a Claude Code session that was not part of
that conversation** (a separate session, opened later, with none of that
chat's history). Since that session doesn't have the context, chat has to
write it all down as a self-contained prompt — that's the rest of Section
4 (format, template, delivery mechanics). Chat drafts the prompt, delivers
it as a file, Tom pastes it into Claude Code.

**In practice, for Tom, Path B is the more common path for anything code-
related** — the normal habit is design/discussion in Claude.ai chat first,
then bringing the resulting CC prompt to a Claude Code session to execute.
Path A is what's happening in the narrower case of an already-open Claude
Code session being given a direct, undocumented instruction (as in most of
an ongoing debugging or doc-sync session) — not the default assumption for
"a code change is needed."

**If unsure which path applies, ask one question: does the session that
will make the edit already have everything it needs from its own
conversation, or does it need a written-down spec because it wasn't part
of the conversation where this was decided?** The former is Path A — don't
manufacture a prompt file to hand to yourself. The latter is Path B.

### 4b. Path B — drafting a CC prompt in chat, for a separate Claude Code session

*Mirrored as Claude.ai skill: `cc-prompt-structure` — update both when this section changes. The skill covers Path B only.*

### Why (Path B only)
- Fewer tokens consumed in chat
- Changes apply directly to the correct files once pasted
- No copy/paste errors from inline chat text

### Format for a CC prompt
Each prompt must be:
1. **Self-contained** — includes all context CC needs (file path, what to change, why)
2. **Single responsibility** — one logical change per prompt
3. **File-specific** — always names the exact file(s) to modify
4. **Rules copied in, not referenced** — copy any applicable project rule into the prompt's `Rules:` section verbatim. The Claude Code session reading the prompt may not have the same skills or docs loaded, so a pointer like "see BestMethods" is not enough.

### CC prompt template
```
File: src/[path/to/file.jsx]

Context: [1-2 sentences about what this file does and why we're changing it]

Change: [Precise description of what to add/modify/remove]

Rules:
- [Any project-specific rules that apply, e.g. "All Firestore refs through firestorePaths.js"]
- [e.g. "No && chaining in PowerShell"]
- [e.g. "Always --legacy-peer-deps"]
```

Keep `Change:` precise enough that Claude Code can't misread it: name the function, component, or section; say where new code goes; and state the expected behavior after the change. Include a code snippet only when the exact text matters (a config value, a regex, a specific import) — otherwise describe the change and let Claude Code write it.

### One file per prompt
Never combine full-file rewrites or edits to multiple files into a single CC
prompt — even for closely related changes like an end-of-session doc sync
touching several MD files. Large multi-file prompts risk truncation in the
chat window before they can be copied. Generate one prompt per file, even if
it means pasting several prompts in sequence.

### Nested code fences in CC prompts
If a CC prompt's content itself contains a fenced code block (e.g. an MD file
rewrite that includes its own ``` SQL/code block, run-order references, etc.),
wrap the entire CC prompt in four backticks (````) instead of three. Matching
fence depth between the outer prompt and an inner block causes the inner
closing fence to prematurely close the outer one — splitting the prompt into
multiple disconnected chat windows and breaking copy-paste.

### CC prompts are delivered as downloadable MD files
Every CC prompt — whether for a code file, a new component, or an end-of-session
doc update — must be delivered as a downloadable `.md` file, not as inline chat text.

**Why:**
- MD files can be opened and copied in full without scrolling or truncation risk
- Files persist in the session for reference if Claude Code needs to be re-run
- Naming convention makes it clear which file each prompt targets

**Naming convention:** `CC_[ShortDescription].md`
Examples: `CC_TournamentResultsPDF.md`, `CC_AppJsx_ResultsRoute.md`, `CC_SessionStarter.md`

**One MD file per CC prompt** — same rule as one prompt per file. Never combine
multiple CC prompts into a single MD file.

**How:** Claude uses the `create_file` tool to write each CC prompt to
`/mnt/user-data/outputs/CC_[ShortDescription].md`, then presents all CC prompt
files together at the end using `present_files`. Tom downloads and pastes into
Claude Code in VS Code.

**This applies whenever Path B (Section 4a) is the right path — i.e. chat
is drafting for a separate Claude Code session to consume later.** It does
not apply to Path A (Claude Code editing directly) — see 4a before assuming
this section governs the current session.

---

### 4c. When to use chat vs Claude Code

This table is about where *design/analysis* work happens, not a claim that
Claude Code can't touch MD files or that chat is the only place to review
them. Note the asymmetry with Section 14: for **doc updates**, a Claude
Code session with a local clone writing directly *is* the default path
(5b). For **code changes**, there's no equivalent single default — which
path applies depends on where the design work happened (4a), and in
practice that's chat more often than not.

| Use chat (Claude.ai) | Use Claude Code (VS Code) |
|---------------------|--------------------------|
| Design decisions | Executing a change — either from a Path B prompt just pasted in, or Path A when the change is decided in the same live conversation |
| Data model discussions | Bug fixes |
| Architecture planning | File creation |
| Drafting a CC prompt to hand off to Claude Code (Path B — the common case for code) | Reviewing/editing MD files directly (default path, Section 14) |
| — | Running terminal commands |

---

## 5. MD File Protocols

### 5a. Standard MD files — every project must have all of these
- `SessionStarter.md` — updated every session (most critical)
- `TechnicalArchitecture.md` — updated when stack/models change
- `ProjectRoadmap.md` — updated as phases complete
- `DecisionLog.md` — append-only; never delete entries
- `IssuesTracker.md` — move issues between Open/Deferred/Resolved
- `BestMethods.md` — add lessons as they are learned
- `TimeLog.md` — duration + one-sentence summary per session

### 5b. MD file update mechanics — updated 2026-08-27

*This section covers only the mechanics of **how** a doc update gets written to disk. For **when** this runs, **what else** happens alongside it (Session Summary, commit message, Notion), and the full ordered procedure, see Section 14 — this section is one step inside that procedure, not a standalone trigger.*

**Which repo:** write to the docs repo Section 2's Docs Repo column names for this project — `dataforge-standards` (public) or `dataforge-standards-private`. Keep a local clone of each side by side under `C:\Dev_Projects\`. Everything below applies identically to both.

**Default path — Claude Code session with a local clone of the project's docs repo:**
1. Tom gives Claude Code a plain-language summary of what happened this session — facts only. No assumed line numbers, no assumed "current text reads X" snippets, no pre-assigned AD/PD/ISSUE/BM numbers. Can be typed directly into Claude Code, or pasted in from a Claude.ai chat conversation that did the actual design/analysis work — see Section 14c for the formal version of this handoff (the Session Summary file).
2. Claude Code reads each affected file's **current, live content** directly — via its own file tools against the local clone — before writing anything to it.
3. Claude Code determines the next-available AD/PD/ISSUE/BM number itself, by checking the live file at write time — **but first confirm the project actually numbers that file's entries at all.** The `grep -oE "^### (AD|PD|DD|BM|ISSUE)-[0-9]+" *.md | sort -t- -k2 -n -u | tail -20` pattern assumes per-entry `PREFIX-NNN` headers; not every project's files follow it (e.g. AFAS's DecisionLog logs decisions in session-grouped tables with no per-decision ID, and AFAS's BestMethods uses plain titles with no BM-NNN at all). When a project deviates, match that project's own established convention rather than forcing this template onto it — don't invent numbering a project has never used. Numbers (where they exist) are never pre-assigned by Tom in the summary — see the rationale below for why.
4. Claude Code writes the changes directly to disk. No intermediate `CC_*.md` prompt file is generated for docs updates — same reasoning as Path A in Section 4a: this session already has the file open, so an intermediate artifact would be pure overhead.
5. Once Tom says to proceed, Claude Code commits and pushes the project's docs repo directly, following Section 5d's branch discipline and using the commit message format from Section 14e.
6. **Notion does not sync automatically** when this happens in Claude Code — see Section 14f. Do a short Claude.ai chat check-in afterward if the Notion row needs updating for this session, or update it by hand.

**Fallback path — Claude.ai chat only, no Claude Code available in the thread:** generate one CC prompt MD file per changed doc (Section 4's format/naming — `CC_[ShortDescription].md`), for Tom to paste into a separate Claude Code session, which writes to disk and commits. Use this only when there's no Claude Code session to write directly in.

**Why direct writing is the default now:** the original flow had Tom pre-drafting CC prompts (in a chat session, working from that session's own memory of file state) with specific AD/PD/ISSUE/BM numbers already baked in, while a separate Claude Code session was independently writing to the same files in parallel. That's a race condition, not a file-count problem — two different bugs found this way got assigned the same ISSUE number, and a batch of BestMethods entries were prompted to insert at a number three sessions' worth of entries had already passed. Direct writing collapses this to one point where "what's the next number" gets decided, immediately before it's used, so there's nothing to go stale.

No manual re-upload to Claude Project needed either way. For public-docs projects, GitHub commit = live for next session. For private-docs projects, the commit is live only once Tom clicks "Sync now" in Project knowledge (Section 3b-2) — so after pushing to `dataforge-standards-private`, Claude Code ends with a one-line reminder: "Pushed — click Sync now in the [Project] Claude Project before the next chat."

**Do not rely on screenshots to capture updated MD content — always get the text.**

### 5c. Rules for writing MD files
- **No duplicate information** — if a fact lives in TechnicalArchitecture, do not repeat it in SessionStarter. Reference it instead.
- **No sensitive data in MD files** — no API keys, tokens, passwords, connection strings. Use `[see local.settings.json]` or `[env var: VARIABLE_NAME]` as placeholders.
- **No screenshots for critical info** — tokens, API keys, emails, IDs must be copy/pasted as text, never captured in images.
- **Keep SessionStarter lean** — it is loaded every session and consumes tokens. Link to other docs for detail.
- **DecisionLog is append-only** — never edit or delete past entries; mark superseded decisions as `Superseded by [ID]`.
- **Every doc carries a dated header near the top** — `Last updated: YYYY-MM-DD` (a short session note, e.g. `(Session N)`, is encouraged but not required). ISO date, not a prose month or a slash-formatted date. SessionStarter.md additionally carries the `**Protocol:** Load MASTER_CLAUDE_PROTOCOL.md before this file.` / `Repo: github.com/Whit19/dataforge-standards` lines right under its title (`dataforge-standards-private` for a private-docs project) — every project's SessionStarter must have both; a new project's kickoff should include them from the start rather than discovering the gap later.

### 5d. Git Branch Discipline — all repos

**Applies to every repo Claude Code commits to — `dataforge-standards`,
`dataforge-standards-private`, and every private code repo (AFAS, etc.)
alike.** This section
exists because CC has, on more than one occasion, committed real
session work to a newly created feature/docs branch instead of `main`,
without being asked to — orphaning already-correct, already-tested
fixes off of `main` until caught manually via GitHub's UI.

**Before making any commit, CC must:**
1. Run `git branch --show-current` (or equivalent) and confirm the
   result is `main`.
2. If it is not `main`: run `git checkout main` and `git pull` first.
   Do not commit to whatever branch happens to be currently checked
   out without first confirming it's `main`.
3. Never create a new branch on Claude's or CC's own initiative. A
   branch is only created when Tom explicitly asks for one by name
   (e.g. for a deliberate PR-review workflow) — "let's make a branch
   for this" or similar, said in plain language, not inferred from
   context.
4. After committing, push directly to `origin main` — not to a
   feature branch, and not opening a PR unless Tom explicitly asked
   for a PR-based review flow for that specific piece of work.

**If CC finds itself already on a non-main branch it didn't expect**
(e.g. left over from a prior session, or created by mistake), it
should stop, tell Tom which branch it's on and why it looks
unexpected, and wait for Tom's direction rather than either committing
there or unilaterally switching and proceeding.

**Rationale:** This project has no CI/CD pipeline — a commit to a
branch other than `main` does not get deployed, does not show up in
next-session's `curl` fetch or GitHub-integration sync of the docs repo
(both read `main`), and is invisible to any
future session unless someone happens to notice it in GitHub's branch
list. The cost of checking `git branch --show-current` before every
commit is trivial; the cost of a silently orphaned branch has already
required two rounds of manual cleanup this week alone.

---

## 6. Security Rules — Non-Negotiable

- **Never put API keys, tokens, passwords, or connection strings in MD files or chat**
- **Never read sensitive values from screenshots** — always require copy/paste as text
- **Environment variables only** for secrets: `local.settings.json` (Azure), `.env` (Node.js), Firebase App Settings
- **`.env` and `local.settings.json` are always in `.gitignore`** — confirm before first commit on any project
- **`serviceAccountKey.json` is never committed** — delete after use
- When referencing a key/token in docs, use the variable name only: e.g. `ANTHROPIC_API_KEY` — never the value
- **A private docs repo is not a place for secrets either.** `dataforge-standards-private` follows every rule above exactly like the public repo; private limits who can read it, it doesn't make it a vault
- **Never put a GitHub token in Project Instructions** to let `curl` reach a private repo — private docs are read via the GitHub integration (Section 3b-2)

---

## 6a. No Dollar Amounts in Docs Repos

**Never write a dollar amount, account balance, transaction value, net
worth figure, or any other currency figure into any md file in the
`dataforge-standards` repo.** This repo is public (Section 3a) — specific
financial figures don't belong there even though the rest of the project
detail does.

**This rule applies to `dataforge-standards-private` too — Tom's decision,
2026-12-03.** Making AFAS's docs private reduces the exposure, but it does
not relax this rule: write qualitatively in both repos. Figures live in the
project's own data stores (for AFAS, FinanceDB / Power BI), never in md
files.

- Use qualitative language instead of a figure: "a large deposit," "the
  mortgage balance," "reconciled to the penny" (without the actual numbers
  either side of that reconciliation), row/transaction counts, percentages,
  or relative language ("increased" instead of "+$X") where the number
  itself isn't the point of the sentence.
- Row counts, dates, percentages, and other non-currency quantities
  (transaction counts, account counts, script numbers) are fine — this rule
  is about currency figures specifically, not all numbers.
- **No historical exemption — this applies to append-only records too, not
  just live-state content.** An earlier version of this rule exempted
  DecisionLog/BestMethods/TimeLog's historical entries on the theory that
  they "describe what actually happened at the time" and are append-only
  (Section 5c). That exemption is retired: a public repo exposes a real
  figure (net worth, salary, account balance, home value) exactly the same
  whether it's labeled "historical" or "current" — the append-only
  property protects against *losing* information, not against *exposing*
  it. A past session's writeup still gets the fact on record; it just
  states the fact qualitatively, the same as a live-state table would.
- A **live-state** table (one that gets rewritten every session to reflect
  current reality) should stop carrying dollar figures the next time it's
  touched — e.g. SessionStarter.md's Net Worth Summary now points at the
  Power BI report / `vw_net_worth` instead of hardcoding a total.
- Any doc-sync (Section 14) or DecisionLog/BestMethods/TimeLog entry,
  historical or current, that would introduce a dollar figure must rephrase
  it qualitatively instead — no exceptions by file or by section.
- This repo's own history still contains dollar figures committed before
  this rule tightened (2026-10-14) — see the companion git-history cleanup
  for closing that gap retroactively. A tightened rule governs what gets
  committed from here forward; it doesn't by itself erase what's already
  pushed.

---

## 7. Windows / PowerShell Rules

These apply to every project. No exceptions.

| Rule | Detail |
|------|--------|
| No `&&` chaining | PowerShell does not support `&&`. Run commands sequentially or use `;` |
| Always `--legacy-peer-deps` | Required for all projects using vite-plugin-pwa. Never plain `npm install` |
| Keep projects outside OneDrive | `node_modules` + OneDrive = corruption and build errors |
| `npm run build` before `firebase deploy` | Always build first; never deploy a stale build |
| Functions deploy separately | `firebase deploy --only functions` — not bundled with hosting deploy |

---

## 8. Firebase / Firestore Rules

| Rule | Detail |
|------|--------|
| All Firestore refs through `firestorePaths.js` | Never inline collection/doc refs in components |
| All constants in `constants.js` | Never hardcode collection names, status strings, or format labels in JSX |
| `persistentLocalCache` API | `enableIndexedDbPersistence()` is deprecated — do not use |
| Offline cold-start | `setLoading(false)` must NOT be inside `await loadProfile()` — app spins forever if Firestore is offline |
| Cloud Function public access | Must be set manually in Cloud Run console after every new function deploy |
| `functions/.env` never committed | Always in `.gitignore` |
| Every new Firebase project | Separate Firebase project per app — never share a Firebase project across apps |

---

## 9. PWA Rules

| Rule | Detail |
|------|--------|
| `injectManifest` + `rollupFormat: 'iife'` | Only SW strategy that works with Firebase + iOS |
| `index.html` → `no-cache` | Add to `firebase.json` |
| SW files → `no-cache` | Same — stale SW = invisible updates |
| `*.js` / `*.css` → `immutable` | Hashed filenames are safe to cache forever |
| `window.confirm()` blocked in PWA standalone | Always use inline confirmation UI |
| `user-scalable=no` is accessibility violation | Use `maximum-scale=5.0` instead |
| VAPID key: copy/paste only | Never retype — one wrong character = push silently fails |
| PWA icons: white background | 180px (Apple touch), 192px, 512px |

---

## 9a. Google Apps Script Rules

These apply to any project built on Google Apps Script (currently: Kids HQ / HQ Dashboard). Sections 7–9 are React/Firebase-specific and don't cover this stack.

| Rule | Detail |
|------|--------|
| Deployment account must match the account the script actually accesses | Apps Script's "Execute as: Me" silently binds to whoever is logged into the browser at Deploy time — there's no error until the first run that needs that account's Gmail/Calendar/Sheets access and it fails. Always confirm the correct Google account is logged in before deploying. |
| Secrets live in Script Properties, never hardcoded in the `.gs` file or written to the Sheet | Apps Script's equivalent of `.env`/`local.settings.json`. A secret pasted into a cell or a code literal is visible to anyone who can open the Sheet or view the script. |
| A secret must never round-trip through a settings UI back into the Sheet | If a settings page reads a key to display or confirm it, scrub it before writing anything back — a round-trip can silently re-persist it somewhere less protected than Script Properties. |

---

## 9b. Azure Functions + SQL Rules

These apply to any project built on Azure Functions + Azure SQL (currently: AFAS). Sections 7–9 are React/Firebase-specific and don't cover this stack.

| Rule | Detail |
|------|--------|
| Insert-only, not MERGE, for monthly re-import of manually-reviewed data | A `MERGE ... WHEN MATCHED THEN UPDATE` silently reverts any manual categorization or correction on every re-sync that happens to re-match an already-fixed row. If a row's non-key fields can be hand-edited after import, re-importing that source must insert new rows only and never touch an existing one. |
| `local.settings.json` (local) and the deployed Function App's Settings (cloud) must be kept in parity | A value present only locally works in dev and silently fails — or runs on stale config — once deployed, with no error marking the divergence. |
| "Succeeded" at the function level does not prove the internal work succeeded | Check Application Insights traces (or equivalent per-step logging) for the actual outcome — a function can log overall success while an internal step silently wrote zero rows. |
| Azure SQL serverless auto-pause can collide with a scheduled timer trigger | A paused database causes a connection timeout that can present as a normal failure, or even as a reported "Succeeded," depending on where the pause lands in the call chain. Either build in a resume-and-wait step before scheduled work runs, or adopt a manual resume-then-trigger procedure as deliberate, documented policy — not an unexplained flaky failure. |

---

## 10. Debugging Protocol

**Do not jump to conclusions. Look for the most obvious solution first.**

1. Read the error message fully before forming a hypothesis
2. Check the most obvious cause first (typo, wrong import path, missing file)
3. Upload the relevant source files before asking Claude to diagnose logic bugs — do not ask Claude to guess
4. State what you have already tried before asking for help
5. One fix at a time — do not stack multiple speculative changes

---

## 11. Decision Log Protocol

Every architectural or product decision gets logged. Format:

```markdown
### [PROJECT-PREFIX]-[NNN] — [Short title]
**Decision:** What was decided
**Rationale:** Why
**Alternatives considered:** What else was on the table
**Status:** Active | Superseded by [ID]
```

**Prefix registry — covers DecisionLog, IssuesTracker, and BestMethods for every project (not by client — see Section 13a). Section 12's issue prefixes live here too, not in a second table.**

| Project | Decision Prefix | Issue Prefix | BestMethods Numbering |
|---------|-----------------|--------------|------------------------|
| UP Golf | DEC | ISS | unnumbered (prose titles) |
| Club Golf | CGAD | CGI | unnumbered |
| AFAS | AFAS | ISSUE | unnumbered |
| HQ Dashboard | AD / DD / PD | HQI | BM-NNN |
| TNPL | TP | TPI | unnumbered |

**Every prefix in this table must be unique across the whole registry — a Decision Prefix never collides with another project's Decision Prefix, and likewise for Issue Prefix, even though the two columns don't need to match each other within a project.** This was violated twice in practice before this rule existed: UP Golf and TNPL both used `ISS` (TNPL renamed to `TPI`), and AFAS and HQ Dashboard both used `ISSUE` (HQ Dashboard renamed to `HQI`). **Before assigning a new project's prefixes (Section 13's kickoff), check this table first** — don't pick a prefix that merely looks distinct; grep the whole repo for it.

*When a new project starts under an existing client, it gets its own prefix — never reuses another project's prefix, even under the same client. E.g. if MicroSynergies resumes: `ask-the-docs` → ATD, `tech-team-wiki` → TTW, `knowledge-hub` → KH.*

**A project may split its own prefix into category-based sub-prefixes** (e.g. HQ Dashboard's AD / DD / PD for Architecture / Design / Product decisions, each with its own independent numbering) when the categories are genuinely distinct kinds of decision, not just a historical accident. This does not violate "one repo = one prefix" (Section 2) — the repo/project still has exactly one *family* of prefixes, reserved for it alone; the split is one level below that, by decision type. Don't introduce a new sub-prefix casually — only when a project has a real, recurring need to distinguish categories of decision the way HQ Dashboard does.

**Always check the DecisionLog for the next available ID before adding an entry** — per sub-prefix, if the project uses them.

**This is the default format for a new project or a project that already uses it.** Not every live project follows the per-decision `### PREFIX-NNN` header format — AFAS's DecisionLog logs decisions in session-grouped `Date | Decision | Rows` tables instead, with no per-decision ID. When a project has an established convention that differs from this section, match that project's own convention rather than forcing this template onto it retroactively (see the same hedge in Section 5b step 3).

---

## 12. Issues Tracker Protocol

Every bug or deferred item gets logged. Format:

```markdown
### [PREFIX]-[NNN] — [Short title]
**Status:** Open | Deferred | Resolved
**Description:** What the issue is
**Resolution:** (fill in when resolved)
```

**Never silently fix an issue without logging it — even small ones that affect behavior.**

**Issue prefixes for every project live in Section 11's prefix registry, not a separate table here** — check there before assigning a new one.

**This is the default format for a new project or a project that already uses it.** A project may use a richer format instead — e.g. Club Golf's table-based `CGI-NNN` tracker with explicit Type and Priority columns, split into Open/Deferred/Resolved sections — as long as every entry is still identifiable by ID and status. When a project has an established convention that differs from this section, match that project's own convention rather than forcing this template onto it retroactively (same hedge as Section 11).

**Type and Priority are optional standard fields, not just a Club Golf quirk.** A project may add `**Type:** Bug | Decision Needed | Feature Gap | Deferred | Architecture` and/or `**Priority:** P1 (blocking) | P2 (important, non-blocking) | P3 (nice to have)` to the default block format, or as extra table columns — adopt either, both, or neither per project; they're genuinely useful but not required.

---

## 13. New Project Checklist

Run this every time a new project starts. Use `NEW_PROJECT_KICKOFF.md`
(root of `dataforge-standards`, alongside this file) as the actual prompt
to paste into a new Claude.ai chat — it walks through every item below
interactively and generates the MD files and Project Instructions block
for you.

- [ ] **Decide docs visibility: Public or Private** — the kickoff prompt asks this explicitly; don't default silently. Choose Private when the docs would carry anything that shouldn't be world-readable: client-confidential detail, personal financial data, internal architecture a client wouldn't want published. Record it in Section 2's Docs Repo column.
- [ ] Create GitHub code repo (private) — source code only, no docs folder needed
- [ ] Create project subfolder in the chosen docs repo (`dataforge-standards` for Public, `dataforge-standards-private` for Private) — add all 7 standard MD files and commit
- [ ] Create Claude Project in claude.ai and set up doc access per Section 3b:
  - **Public:** paste raw GitHub URLs for all 7 docs + master protocol into Project Instructions (3b-1 bootstrap)
  - **Private:** add only `dataforge-standards-private/[Project]/` to Project knowledge via the GitHub integration, then paste the private-variant bootstrap (3b-2) into Project Instructions
- [ ] Add a row to Section 2's table (including Docs Repo) and the project's folder to Section 3a's tree for the right repo
- [ ] Confirm `.gitignore` covers `.env`, `local.settings.json`, `node_modules` — do NOT gitignore the whole `.claude` folder if the project uses any project-level Claude Code Skills (see Section 13b); those should stay committed
- [ ] Add project-level Claude Code Skills if applicable (e.g. `pwa-firebase-rules` for React/Vite/Firebase projects) — see Section 13b

**Handled automatically via the Notion connector (Claude.ai chat only — see Section 14f):**
Claude creates the Notion Projects database row, sets Status to Planning/In Progress,
adds local folder + OneDrive folder paths, adds the GitHub repo URL, and links
Services rows, as part of running the kickoff prompt. Confirm the row looks right
in Notion rather than re-entering it by hand.

### 13a. Multi-project clients

Client relationships never get encoded into repo names, `dataforge-standards`
subfolder names, or DecisionLog prefixes. A client with multiple projects
(e.g. MicroSynergies with `ask-the-docs`, `tech-team-wiki`, `knowledge-hub`)
gets one repo + one docs subfolder + one prefix *per project*, exactly as if
each were an unrelated client. The only place "this project belongs to this
client" is recorded is a Client field/relation on the Notion Projects database
row. Never create a single combined docs folder or repo for "the client" as
a whole.

### 13b. Claude Code Skills at project setup

Personal skills (`cc-prompt-delivery`, `powershell-windows-rules`,
`session-docs-protocol`, living in `~/.claude/skills/`) apply automatically
to every new project — nothing to do. Project-specific skills
(e.g. `pwa-firebase-rules`) need to be copied into `.claude/skills/` inside
the new repo and committed, so they're available on any machine, not just
the one where they were first created.

---

## 14. "Update the Docs" — Full Procedure

**This is the single, complete procedure for the "Update the docs" trigger.**
Everything that happens as a result of that phrase lives in this section —
if you're looking for what to do when Tom says it, start and end here;
14d points out to Section 5b for file-writing mechanics and nowhere else.

### 14a. Trigger — read this before doing anything else

**Only when Tom explicitly says "Update the docs"** (or unambiguous
equivalent, e.g. "sync the docs"). Not before, not proactively, not because
a new decision/issue/lesson came up mid-session that "clearly belongs in a
doc eventually" — note that it happened, keep working, and fold it in once
the trigger actually fires.

**Never ask whether to update docs, or offer to.** Asking mid-session
("want me to log this now?") is its own form of the violation this section
prohibits, not a safe workaround of it — wait for the explicit trigger
silently, the same as any other deferred action.

**Only update MD files that actually changed this session** — not all 7
every time. The standard file set is Section 5a's list; here's the same
list with the update condition for each:
- `SessionStarter.md` — almost always needs updating (status, completed items, next priorities)
- `ProjectRoadmap.md` — update if phases or tasks changed
- `DecisionLog.md` — append only if new decisions were made (append-only — see 5c)
- `IssuesTracker.md` — update if issues were opened, deferred, or resolved
- `TechnicalArchitecture.md` — update only if stack or data models changed
- `BestMethods.md` — update only if new lessons were learned
- `TimeLog.md` — always update (duration + one-sentence summary)

### 14b. Which case applies — same fork as Section 4a, applied to docs

Just as important to get right here as it is for code, and for the same
underlying reason: **Claude.ai chat has no git write access to either docs
repo** (it can `curl` the public one or read synced project knowledge for
the private one, but cannot commit to either)
— so which case applies determines whether a handoff step is even possible
to skip.

**Case 1 — Claude Code did the session's actual work** (an AFAS coding
session, a debugging session, a session like this one). Claude Code
already knows everything that happened. When Tom says "update the docs,"
skip straight to 14d — no handoff file needed, nothing missing.

**Case 2 — Claude.ai chat did the session's actual work** (a design,
discussion, or decision-making conversation with no repo access involved).
Chat cannot write the files itself no matter how thoroughly it understood
the session — it has to hand off to a Claude Code session that can. Go to
14c first.

### 14c. Chat's handoff — facts for the docs, plus chat's own Session Summary (Case 2 only)

When "update the docs" is said in a Claude.ai chat session that did the
session's actual work, chat produces **one self-contained file**,
delivered the same way as a CC prompt (Section 4b's
`create_file`/`present_files` mechanic) but named distinctly —
`SessionSummary_[Project]_[YYYY-MM-DD].md` — so it doesn't get confused
with a single targeted code-change prompt. It has two parts, held to two
different standards:

**Part 1 — facts for the doc files, not pre-drafted doc text.** This
mirrors 5b step 1 exactly — state what happened (decisions made, issues
found/resolved, lessons learned, specific numbers/dollar amounts/file
names, whatever is factually true of the session) and do **not**
pre-draft exact replacement text for DecisionLog/IssuesTracker/
BestMethods/SessionStarter/TechnicalArchitecture, assume line numbers, or
pre-assign AD/PD/ISSUE/BM numbers. Claude Code will read each affected
file's live content itself in 14d and decide how to apply the facts — a
pre-drafted "here's what DecisionLog should now say" section skips that
live-verification step and risks writing something that no longer matches
the file Claude Code actually finds (see 14e for what happens when a fact
here turns out not to hold up against live data — it happens, and it's
not a failure of this process, it's the process catching something).
Cover everything relevant, even if it doesn't obviously map to one file —
anything left out effectively didn't happen, from Claude Code's side of
the handoff.

**Part 2 — chat's own draft Session Summary (the 14e format: a bulleted
list of what was accomplished).** Unlike Part 1, chat should draft this in
full — it's not a live file being verified against, it's a narrative
recap, and chat has the most complete view of the session to write it
from. **Use this draft to run 14f's Notion sync immediately, in this same
chat turn — don't wait for Claude Code.** Claude Code will independently
produce its own commit-message-level summary when it actually writes the
files in 14e (it has to; only it knows what ended up on disk after
verification), and that version can end up worded slightly differently
from what's already in Notion if verification surfaced a correction —
that's an acceptable, low-stakes gap. Notion is a casual log for people,
not a source of truth any future session reads back from; the commit
history and the doc files themselves are.

### 14d. Write the files

Follow Section 5b's mechanics exactly: **default is a Claude Code session
with a local clone of the project's docs repo (public or private, per
Section 2) reading live content and writing directly to disk** (no intermediate `CC_*.md` prompt file). If the session
originated in chat (Case 2), the "plain-language summary" 5b step 1
describes **is** the Session Summary file from 14c — Claude Code reads it,
then reads each affected file's live content itself exactly as 5b already
specifies. The handoff file is an input to that verification, not a set of
instructions to apply without checking.

No Claude Project re-upload needed either way — Claude fetches latest via
URL at next session start (or via an explicit "Read the docs," Section 3d).
For a private-docs project, "latest" means "as of Tom's last Sync now" —
see 5b's post-push reminder.

Once Tom says to proceed, commit and push the project's docs repo directly,
following Section 5d's branch discipline (confirm `main` before committing)
and the commit message format in 14e below.

### 14e. Finalize the commit message (and the Session Summary, if there's no chat draft to start from)

**The commit message is always produced by whoever performs 14d's write —
normally Claude Code — regardless of whether chat drafted anything in
14c.** Only the session that actually wrote the files knows what ended up
on disk after live verification, so the commit message has to be generated
fresh at this point, not copied from a draft.

**The Session Summary is different: if chat already drafted one in 14c
(Part 2), start from that** rather than writing a new one from scratch —
it was already well-informed at the time, and re-deriving it independently
just duplicates work chat already did. Adjust it only if 14d's live-file
verification turned up something the draft got wrong or couldn't have
known (a stale count, a claim the live data doesn't support, a file that
changed since the handoff was written) — **when that happens, say so
plainly rather than silently editing it**, since it's evidence the process
caught something real. If there's no chat draft (Case 1, or a Case 2
handoff that only had Part 1), draft the Session Summary here from
scratch, the same as before.

Both generated automatically as part of this same turn — no separate
prompt needed, and not optional.

**Session Summary** — a bulleted or numbered list of what was accomplished,
not a single prose paragraph. One item per fix/finding/decision, written
plainly (what happened, not just an issue number). Optionally lead with one
short sentence of framing if the session had a clear throughline, but the
substance goes in the list. Covers: what was built or fixed, any
significant debugging/environment issues resolved, current status of the
project.

**GitHub commit message** — conventional commit format:
```
<type>: <short summary line>

<bullet: what changed>
<bullet: what changed>
<bullet: why or outcome>
```
Types: `feat` (new feature), `fix` (bug fix), `chore` (config/docs/tooling),
`refactor` (code change, no behavior change).

**TimeLog.md's summary line** should match the Session Summary in tone and
brevity — one sentence capturing the session's main accomplishment. This is
the same TimeLog update referenced in 14a's file list, not a separate step.

### 14f. Sync Notion (chat sessions only)

Notion is connected via the Notion MCP connector **in Claude.ai chat only.**
Claude Code has no access to it — connecting a service in claude.ai does
not extend to Claude Code, which would need its own separate MCP server
setup to reach Notion at all. **A Claude Code session doing 14d does not
have Notion access and skips this entirely.**

**Two different timings depending on which case applied in 14b:**

- **Case 2 (chat did the session):** already done. Chat ran this step back
  in 14c, immediately, using its own Part 2 draft — no round trip. Nothing
  further needed here once 14d/14e finish writing and committing.
- **Case 1 (Claude Code did the session):** chat wasn't part of the work
  and has nothing to draft from, so it needs 14e's finalized Session
  Summary handed to it. Tom brings that text to a Claude.ai chat session
  (the same one or a fresh one — Notion access is the only requirement)
  specifically to run this step, and chat uses it **verbatim** — it should
  not try to reconstruct its own summary of a session it wasn't part of.

When running in chat (either case above), fully automatic, no confirmation needed:
1. Update the `Last Updated` date property on the project's Notion page
   (Projects data source, page ID `37462bde-ae68-80a2-ab5a-c2f6fcbae3c6`
   for Kids HQ) to the session's date, via `notion-update-page` with
   `update_properties`, setting `date:Last Updated:start` to today and
   `date:Last Updated:is_datetime` to `0`. Happens every time docs are
   updated at session end via chat — not just when something notable
   changed — so the Notion row always reflects the most recent session date.
2. Update Status if the session moved the project to a new phase (e.g.
   Planning → In Progress, or In Progress → Complete).
3. Log the session to the shared "Daily Summaries" database (data source id
   `2284bd95-1027-4c7a-938a-e56a66dfa60d`) via `notion-create-pages`, with
   `Name` = `"{Project Name} — {session date, YYYY-MM-DD}"`, `Date` = the
   session's date, `Project` = relation to this project's row in the
   Projects database, and page body content = the Session Summary being
   used for this case (chat's own Part 2 draft for Case 2, or 14e's
   finalized text for Case 1) — don't write a third, separate summary.
   Applies to every project following this protocol, every time "Update the
   docs" runs, not just Kids HQ.

**Before the first automatic write in a new area of Notion**, confirm the
actual database/property names by reading the schema via the connector
rather than guessing — property names (e.g. "Local Folder" vs "Local Path")
must match exactly or the write will silently create a new property
instead of filling the existing one.

(Kickoff's Notion automation, Section 13, is a separate trigger from
"Update the docs" but follows the same chat-only constraint.)

### 14g. Never do (specific to this trigger)

- Never update, generate, or modify any MD files unless explicitly told "Update the docs" (14a)
- Never ask whether to update docs, or offer to, before that phrase (14a)
- Never touch all 7 files reflexively — only ones that actually changed (14a)
- Never pre-draft exact DecisionLog/IssuesTracker/BestMethods/etc. replacement text in the Part 1 facts handoff — only Part 2 (the Session Summary) is meant to be drafted in full (14c)
- Never generate a `CC_*.md` prompt file for a doc update when a Claude Code session can write directly (14d)
- Never silently edit a chat-drafted Session Summary during 14e without saying so — a correction is worth surfacing, not hiding (14e)
- Never make Case 1 skip the chat round-trip Notion needs, and never make Case 2 wait for one it doesn't need (14f)

---

## 15. What Claude Should Never Do — Quick-Reference Index

Every item here is stated in full, once, in its owning section. This is a
scan list, not a second copy — if you're unsure of the exact rule, follow
the link, don't rely on the one-line summary alone.

- Docs: see 14g in full — don't update/ask-to-update outside the explicit trigger; chat can't write the repo, so a Case 2 doc handoff (14c) always goes through Claude Code, but chat's own Session Summary draft goes to Notion immediately, no round trip
- Code: never make changes unless explicitly asked — no proactive fixes, no "while I'm here" edits
- Security: never write sensitive values into any file or chat response, never read them from screenshots — Section 6
- Session start: never start working before all session docs are loaded — via `curl` (not `web_fetch`) for public-docs projects, via synced project knowledge for private ones (with SessionStarter's date stated) — Section 3b
- Private docs: never `curl` a private repo with a token, never add the whole private repo to one project's knowledge, never move a project public→private without dealing with the public repo's history — Sections 3a, 3b-2, 6
- Debugging: never stack multiple speculative changes at once — Section 10
- Firestore: never inline collection/doc refs outside `firestorePaths.js` — Section 8
- PowerShell: never use `&&` chaining — Section 7
- PWA installs: never `npm install` without `--legacy-peer-deps` — Section 7
- MD files: never duplicate information across them — reference, don't repeat — 5c
- DecisionLog: never re-litigate a decision logged with an Active status — Section 11
- Client relationships: never encode one into a repo name, docs folder, or DecisionLog prefix — Section 13a
