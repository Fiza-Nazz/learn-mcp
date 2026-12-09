# Step 00: Readiness Check Notes

- **Date:** 2026-12-10
- **Repository:** `https://github.com/Fiza-Nazz/learn-mcp` (local `E:\mcp_hackathon\learn-mcp`, synced on `main` at `137b010`)
- **Step 00 status:** **IN PROGRESS / NOT COMPLETE** (CLI checks and Checks 2, 4, 5, 6 pass; Checks 1, 3, 7 and external verifications remain incomplete/pending)
- **Done when:** Done when my fork (`Fiza-Nazz/learn-mcp`) is synced and cloned locally, required tool versions pass (`node >= 24.22.1`, `npm`, `git`, `npx wrangler`), all seven checks and account verifications are resolved honestly, my reflection is recorded, and `step-00-readiness-check/NOTES.md` is reviewed, committed (`step-00: readiness check`), tagged `step-00-done`, and pushed manually in GitHub Desktop.
- **By the end I want to understand:** How the Agent Factory Stack tools, secrets workflow (`.dev.vars` vs `wrangler secret put`), and human-in-the-loop GitHub Desktop workflow fit together before starting Step 01.

---

## Tool Versions

Verified in `E:\mcp_hackathon\learn-mcp`:

| Tool | Verified Version / Status |
| :--- | :--- |
| `node --version` | `v24.22.3` *(Node 24 LTS; meets `>= 24.22.1`)* |
| `npm --version` | `11.11.0` |
| `git --version` | `git version 2.49.0.windows.1` |
| `npx wrangler --version` | `4.171.1` |
| `curl.exe --version` | `curl 8.13.0 (Windows)` |
| `gh --version` | `2.74.2` *(authenticated as `Fiza-Nazz`)* |
| GitHub Desktop | `3.5.5` *(signed in as `Fiza-Nazz`; `Fiza-Nazz/learn-mcp` added on `main`)* |
| Primary IDE / Coding Agent | Google Antigravity *(not OpenCode)* |
| Installed Secondary Reviewer | OpenAI Codex (`26.1201.5006.0`) |

---

## Security & Account Readiness

| Item | Status |
| :--- | :--- |
| GitHub Secret Scanning (`Fiza-Nazz/learn-mcp`) | **ENABLED** *(verified via GitHub API)* |
| GitHub Push Protection (`Fiza-Nazz/learn-mcp`) | **ENABLED** *(verified via GitHub API)* |
| Wrangler authentication (`npx wrangler whoami`) | **Not authenticated** |
| Local production credentials (Cloudflare / Neon / Stripe) | **None detected** |
| Working email access & password/recovery known | **PENDING** *(awaiting learner confirmation)* |
| Bootcamp-only account boundary confirmed | **PENDING** *(awaiting learner confirmation)* |
| `claude.ai` & ChatGPT custom remote MCP support | **PENDING / NOT VERIFIED** *(must be checked before Step 01)* |

---

## Seven Self-Check Results

| Check | Passed? | What I read |
| :--- | :--- | :--- |
| 1. Git and GitHub | **NOT COMPLETE** *(fork `Fiza-Nazz/learn-mcp` cloned, synced to `137b010`, and added in GitHub Desktop on clean `main`; pending manual diff review, one-sentence summary, commit `step-00: readiness check`, tag `step-00-done`, and Push origin)* | Reviewed [SUBMITTING.md](../SUBMITTING.md) and [step-00-readiness-check/README.md](README.md#1-git-and-github) |
| 2. The terminal | **PASS** | Ran `node --version` (`v24.22.3`), `npm --version` (`11.11.0`), `git --version` (`2.49.0.windows.1`), `npx wrangler --version` (`4.171.1`), and verified PowerShell `$env:STOCKROOM_ENV = "dev"` disappears in a new terminal session |
| 3. Reading TypeScript | **PARTIAL** *(answers verified; awaiting learner's independent understanding confirmation)* | Reviewed `checkStock` (`Zod` `.int()`, `await fetch`, `404` `!res.ok` branch) in [README.md](README.md#3-reading-typescript) |
| 4. HTTP, JSON and APIs | **PASS** | Ran `curl.exe -i https://api.github.com/repos/panaversity/learn-mcp` (`HTTP/1.1 200 OK`, `Content-Type: application/json; charset=utf-8`, `"default_branch": "main"`) and reviewed `404` status and `Authorization: Bearer` |
| 5. SQL basics | **PASS** | Solved query (`Karachi Foods \| 500`) and reviewed `SELECT`, `JOIN`, `WHERE` before `GROUP BY`, primary key (`customers.id`), and foreign key (`orders.customer_id`) |
| 6. Keeping secrets safe | **PASS** | Checked [`.gitignore`](../.gitignore) lines keeping `.dev.vars` out of git, verified no `.dev.vars` exists in root, `wrangler secret put NEON_URL` for production, and rotating leaked keys first |
| 7. Working with Claude in a Claude project | **PARTIAL** | Three distinct workflows separated here are **not equivalent**: **(1) Official Claude workflow:** Claude Code inside a Claude project (or Claude Desktop's **Code** tab fallback) with Anthropic's `mcp-server-dev` plugin (`build-mcp-server`, `build-mcp-app`, `build-mcpb` skills via `/`) and no-commit instructions — **NOT SATISFIED** (Claude Desktop is not installed, `claude` CLI fails with exit code `1`, and `mcp-server-dev` is not loaded in Claude); **(2) Documented free/review alternative:** **OpenAI Codex** (`26.1201.5006.0` installed locally, officially documented to read `AGENTS.md` and used for independent milestone reviews; OpenCode is not used); **(3) Chosen primary IDE:** **Google Antigravity**, which is **not** explicitly listed in official bootcamp docs, does not provide Claude Projects or Claude's `mcp-server-dev` `/` skill UI, and reads `.claude/skills/*/SKILL.md` directly from disk while obeying human-in-the-loop approvals and leaving all Git commits/tags/pushes to GitHub Desktop. `claude.ai` and ChatGPT custom remote MCP support remain **PENDING / NOT VERIFIED** |

---

## Step 00 Submission Checklist

- [ ] Your fork exists, is cloned with GitHub Desktop, and is added to a Claude project whose instructions say never to commit or push. (Fork synced to `137b010` and cloned in GitHub Desktop; official Claude workflow is NOT satisfied.)
- [x] `node`, `npm`, `git`, and `npx wrangler` all print their verified versions. (`node v24.22.3`, `npm 11.11.0`, `git 2.49.0.windows.1`, `wrangler 4.171.1`)
- [ ] You passed all seven checks, or read the lessons for the ones you didn't and passed them on a second try. (Checks 1, 3, and 7 remain incomplete or partial.)
- [ ] Reflection: NOTES.md ends with three lines in your own words. (Approved reflection lines added; final review pending.)
- [ ] `step-00-readiness-check/NOTES.md` is committed in GitHub Desktop and pushed to your fork, with the tag `step-00-done`. (File created locally; diff review, commit, tag, and push pending.)

---

## Reflection

- **Learned:** I learned why Step 00 requires Node.js 24.22.1 or later, how `.dev.vars` and `wrangler secret put` separate local and production secrets, and how syncing my fork and reviewing diffs in GitHub Desktop maintain human control over AI-assisted work.
- **Hard:** The challenging parts were upgrading Node.js safely and understanding how Google Antigravity differs from the official Claude Project and `mcp-server-dev` workflow.
- **Next on my own:** I will confirm my understanding of Check 3, verify email and bootcamp-only account readiness, check custom remote MCP support, and complete the GitHub Desktop submission workflow.
