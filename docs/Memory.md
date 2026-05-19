# Tech Digest Bot — Session Memory

> One-stop orientation file. Read this first at the start of every session.
> Updated at the end of every chat. Source of truth for current progress.

---

## Project in one line

Fully automated Python bot: runs on GitHub Actions → asks Gemini to find trending tech topics → generates Obsidian markdown notes → saves to Google Drive. Zero cost, no server.

**Key files:** `Project.md` (full spec) · `Tasks.md` (phase checklist) · `digest.py` (not yet created)

---

## Current Phase

**Phase 1 — Repository & Environment Setup** (in progress — awaiting GitHub repo creation)

---

## Last Session — 2026-05-19

### What was done

- Created all local Phase 1 files: `requirements.txt`, `.gitignore`, `digest.py`, `README.md`
- Pending: user must create GitHub repo `tech-digest-bot` and push these files

### Tasks completed this session

- [x] `requirements.txt` created
- [x] `.gitignore` created
- [x] `digest.py` placeholder with empty `main()` guard
- [x] `README.md` with setup instructions skeleton
- [-] GitHub repo `tech-digest-bot` — awaiting manual creation by user

---

## What's Done (cumulative)

| Phase                         | Status      | Notes                              |
| ----------------------------- | ----------- | ---------------------------------- |
| Tasks.md written              | Done        | All 12 phases captured             |
| Memory.md initialized         | Done        | This file                          |
| Phase 1 local files           | Done        | requirements.txt, .gitignore, etc. |
| GitHub repo creation          | Pending     | Manual step — user must do this    |
| Phases 2–12                   | Not started | —                                  |

---

## Next 3 Tasks (start here next session)

1. **Create GitHub repo** `tech-digest-bot` (manual — user) → push local files
2. **Start Phase 2** — Google Cloud project + Drive API + Service Account setup
3. **Share Drive folders** with service account email

---

## Key Decisions & Constraints

- Model: `gemini-2.0-flash` (free tier — do NOT switch to Pro)
- Auth: Google Service Account only — no OAuth browser flow
- Storage: Drive folder `SecondBrainObsidian/` — sub-folders resolved dynamically at runtime
- Tracker: `covered_topics.json` lives on Drive, tracks ALL 5 topics per run (not just top 3)
- No backend, no database, no always-on server — GitHub Actions cron only
- Upsert on re-run: `upload_markdown()` and `upload_json()` check for existing file ID first

---

## Blockers / Watch-outs

- None yet (pre-implementation)
- Future risk: Gemini occasionally ignores skip list for broad/generic topics — tracker still records them so next run retries

---

## How to update this file (end of every session)

Replace **Last Session** block with today's date and bullet what changed.
Update **Current Phase** if phase advanced.
Update **What's Done** table.
Update **Next 3 Tasks** to reflect the actual next actions.
Add any new decisions or blockers discovered.
