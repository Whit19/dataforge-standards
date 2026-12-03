# New Project Kickoff — DataForge

Last updated: 2026-12-03 (added Docs visibility field and public/private branching per Master Protocol Sections 3a, 3b, 13)

**How to use this:** Fill in the bracketed fields at the top of the
"Prompt to Claude" block below, then paste the *entire* block into a
brand-new Claude.ai chat (this happens *before* a Claude Project exists for
the new work — a plain chat is fine). Everything below the fields refers
back to them — you only fill each one in once. **You can leave Docs
visibility blank** and Claude will ask you before generating anything.

---

## Prompt to Claude

```
New DataForge project kickoff.

Project name:          [e.g. "Caddy Tracker"]
One-line description:  [what it does, who it's for]
Stack:                 [e.g. React + Vite + Firebase | Azure Functions + Python | Node.js + Express]
GitHub repo name:      [e.g. caddy-tracker — will be private]
Local folder:          C:\Dev_Projects\[repo name]
OneDrive ref folder:   C:\Users\tjunk\OneDrive\Documents\_DATAFORGE\_CLIENTS\[ClientName]\   (client work only — delete this line for personal projects)
DecisionLog prefix:    [e.g. CT]
Docs visibility:       [Public | Private — leave blank and Claude will ask]

First, curl MASTER_CLAUDE_PROTOCOL.md from
https://raw.githubusercontent.com/Whit19/dataforge-standards/main/MASTER_CLAUDE_PROTOCOL.md
(curl, not web_fetch) and follow it. Then follow the DataForge New Project
Checklist (Section 13) using the fields above everywhere a value is needed
below.

0. Docs visibility — settle this before anything else.
   If the field is blank or says anything other than Public or Private,
   ask me which it should be and wait for my answer. In the question,
   give me one line on each option:
   - Public → docs go in dataforge-standards (public repo); chat fetches
     them with curl from raw GitHub URLs, no setup.
   - Private → docs go in dataforge-standards-private (private repo); chat
     reads them from Project knowledge via the GitHub integration, and I
     have to click "Sync now" before sessions.
   Point out anything in the fields above that argues for Private
   (client-confidential work, personal financial data, internal
   architecture a client wouldn't want published) — but the choice is mine.
   Also check the prefix registry (Master Protocol Section 11) and tell me
   if the DecisionLog prefix collides with an existing one.

1. Generate all 7 standard MD files for this project, pre-filled with
   what you know so far from the fields above (leave the rest as clear
   placeholders): SessionStarter.md, TechnicalArchitecture.md,
   ProjectRoadmap.md, DecisionLog.md, IssuesTracker.md, BestMethods.md,
   TimeLog.md. These are destined for [GitHub repo name]/ inside the docs
   repo chosen in step 0 (dataforge-standards or
   dataforge-standards-private) — never the project's own code repo.
   SessionStarter.md's "Repo:" line points at that same docs repo.

2. Generate the Project Instructions block I'll paste into this
   project's new Claude Project — the minimal bootstrap snippet per Master
   Protocol Section 3b, in the variant that matches step 0:
   - Public (3b-1): raw GitHub URLs for all 7 docs plus
     MASTER_CLAUDE_PROTOCOL.md (with [GitHub repo name] substituted into
     every URL), the curl fetch command, and the "curl not web_fetch" rule.
   - Private (3b-2): the single curl URL + command for
     MASTER_CLAUDE_PROTOCOL.md from the public repo with the "curl not
     web_fetch" rule; a line saying the 7 docs are in Project knowledge,
     synced from Whit19/dataforge-standards-private/[GitHub repo name]/,
     and must be read from there, not curled; and a line requiring the
     first reply to state SessionStarter.md's "Last updated:" date.
   Either way, end with a line stating that MASTER_CLAUDE_PROTOCOL.md is
   authoritative once loaded and wins any disagreement with this snippet.
   Do not include session-end procedure detail, the CDN-caching
   rationale, or any other paraphrased policy — that content lives only in
   the Master Protocol itself. Never put a GitHub token in it.

3. Present all of the above as downloadable files.

4. Do this automatically via the Notion connector, no confirmation needed
   (Section 14f of the Master Protocol — chat-only; this kickoff always runs
   in a plain Claude.ai chat, so that constraint is automatically satisfied):
   - Create the project row in the Notion Projects database
   - Set Status to Planning or In Progress
   - Add services to the Notion Services database, linked to this project
   - Add the Local folder and OneDrive ref folder paths to the project row
   - Add the GitHub repo URL to the project row
   If this is the first time writing to a given Notion database/property in
   this conversation, read the schema via the connector first rather than
   guessing property names.

5. Then walk me through the remaining checklist items one at a time,
   waiting for my confirmation before moving to the next — these can't be
   automated because they happen outside Notion:
   - Create the GitHub code repo (private), with a /docs folder only if
     this project keeps any client-facing docs outside the docs repos
   - Commit the 7 MD files to [docs repo from step 0]/[GitHub repo name]/
   - Create the Claude Project in claude.ai, then:
     - Public: paste in the Project Instructions block from step 2
     - Private: in Project knowledge → + → GitHub, add
       Whit19/dataforge-standards-private and select ONLY the
       [GitHub repo name]/ folder (never the whole repo); confirm the
       Claude GitHub App has access to that repo; click Sync now; then
       paste in the Project Instructions block from step 2. If the repo
       doesn't show up or the files don't appear after syncing, tell me —
       fallback is uploading the 7 files by hand, not making them public.
   - Give me the lines to add to the Master Protocol: a Section 2 table
     row (including the Docs Repo column), the folder in Section 3a's tree
     for the right repo, and the Section 11 prefix registry row
   - Confirm .gitignore covers .env, local.settings.json, node_modules
     (NOT the whole .claude folder — .claude/skills should stay committed
     if this project uses any project-level Skills)
   - If this is a PWA project (React/Vite/Firebase): copy the
     pwa-firebase-rules skill into .claude/skills/ in the new repo
   - Confirm no secrets exist in any committed file (private docs repo
     included — private is not a vault)

Stop and confirm with me after each item in step 5 rather than assuming
it's done. Step 4's Notion writes don't need confirmation, but tell me
what was written so I can spot-check it in Notion afterward.
```

---

## Notes for whoever reads this later

- This assumes the doc-storage model from Master Protocol Section 3a (docs live in one of two docs repos — `dataforge-standards` public or `dataforge-standards-private` private — never the project's own code repo). If that ever changes, update this template and the checklist together — they drifted apart once already.
- The kickoff `curl`s the Master Protocol first so step 0's question and the prefix check work from the live rules, not this template's paraphrase.
- Switching an existing project from Public to Private later isn't a kickoff task — see Master Protocol Section 3a on moving a project between repos (the public repo's git history keeps the old docs unless purged).
- The `pwa-firebase-rules` Claude Code skill only makes sense for React/Vite/Firebase projects — don't copy it into AFAS or MicroSynergies-style repos.
- `cc-prompt-delivery`, `powershell-windows-rules`, and `session-docs-protocol` are personal skills (`~/.claude/skills/`) and don't need anything project-specific done — they'll already be active in Claude Code for this repo automatically.
