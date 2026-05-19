# CLAUDE.md — Tech Digest Bot

---

## Session Start — Do This First, Every Time

1. Read `Memory.md` — it tells you exactly where the project is, what's done, and what's next.
2. If the task is unclear, read `Project.md` for the full spec before writing any code.
3. Do not load other files unless the task specifically requires them.

The user will say which phase to work on (e.g. "complete Phase 1") — do not re-read `Tasks.md` to determine this.

---

## Session End — Do This Last, Every Time

Update both files before closing the session:

### Memory.md

- Replace the **Last Session** block with today's date
- List every task completed as bullets
- Advance **Current Phase** if the phase changed
- Update the **What's Done** table
- Update **Next 3 Tasks** to the actual next actions
- Add any new decisions, constraints, or blockers discovered

### Tasks.md

- Mark completed tasks `[x]`
- Mark in-progress tasks `[-]`
- Mark deferred/skipped tasks `[~]`
- Never delete tasks — only change status markers

---

## What This Project Is

Single-file Python automation (`digest.py`):

```text
GitHub Actions cron
  → digest.py
      → Gemini API (topic discovery + note generation)
      → Google Drive API (read tracker, write notes, write tracker)
```

No backend. No database. No always-on server. Every run is stateless except for `covered_topics.json` on Drive.

---

## Engineering Principles

### 1. Idempotency — every run must be safe to re-run

- `upload_markdown()` and `upload_json()` must check for an existing file ID before uploading
- Re-running the same day must produce no duplicate files on Drive
- The tracker append must not duplicate entries

### 2. No silent failures

- Never use bare `except:` or `except Exception: pass`
- Always use `r.raise_for_status()` after every HTTP call
- Let `JSONDecodeError` propagate — GitHub Actions will log it as a failure with full traceback
- A failed run that logs clearly beats a "successful" run that silently skipped something

### 3. Single responsibility per function

| Function | Does exactly one thing |
| ---------------------- | -------------------------------------------- |
| `get_drive()` | Authenticate, return Drive client |
| `find_file_id()` | Find one file ID in one folder |
| `download_json()` | Download + parse one JSON file |
| `upload_json()` | Serialize + upsert one JSON file |
| `upload_markdown()` | Upsert one markdown file |
| `discover_topics()` | One Gemini call → top 5 topics JSON |
| `write_note()` | One Gemini call → one complete note string |
| `resolve_folder()` | Category string → Drive folder ID |
| `main()` | Orchestrate all steps in order |

No function should do two of the above jobs.

### 4. Free tier discipline — never exceed limits

- Model: always `gemini-2.0-flash` — never switch to Pro, Flash-Thinking, or any paid model
- API calls per run: exactly 2 Gemini calls (1 discover + 1 per note × 3) = 4 total max
- Drive API calls per run: ~5 (1 download tracker + 3 upload notes + 1 upload tracker)
- GitHub Actions: target under 3 minutes per run
- If you are tempted to add an extra Gemini call, check the free tier math first

### 5. Secrets hygiene — credentials never touch code

- `GEMINI_API_KEY`, `GDRIVE_CREDENTIALS`, `GDRIVE_FOLDER_ID` come from environment variables only
- Never hardcode any key, folder ID, or service account JSON
- Never log credential values — only log non-sensitive metadata (file IDs, topic names, folder names)
- The service account JSON is parsed from the env var string: `json.loads(os.environ["GDRIVE_CREDENTIALS"])`

### 6. Prompt engineering discipline

- Always strip markdown fences from Gemini JSON responses before parsing:
  `re.sub(r"```(?:json)?|```", "", raw).strip()`
- Always enable Google Search grounding for both Gemini calls — without it, output is stale
- Discovery prompt must include: today's date + full skip list of already-covered topic names
- Note generation prompt must include: `Instructions.md` content + topic + category + today's date
- Never truncate `Instructions.md` — pass the full content or the note format will degrade

### 7. No feature creep

- Only implement what `Project.md` specifies
- Phase 12 (extensions) items are backlog only — do not implement unless the user explicitly asks
- If a new idea comes up during a session, note it in `Memory.md` under a "Future Ideas" section, then stop
- Three focused lines beat a clever abstraction the project doesn't need

### 8. Code style — Python 3.11

- Type hints on all function signatures
- `snake_case` for all functions, variables, file names
- No `print()` for logging — use `print()` only if no logging library is set up, but prefix with step numbers: `print("[1/5] Downloading tracker...")`
- No commented-out code in commits
- No `TODO` comments — put todos in `Tasks.md` instead
- Keep `digest.py` as a single file — do not split into modules unless the file exceeds ~500 lines

### 9. Obsidian note integrity

- Every generated note must have valid YAML frontmatter: `title`, `date`, `tags`, `topic`, `source`
- The filename saved to Drive must be the exact claim-based title from the frontmatter + `.md`
- Never truncate or post-process the note content — return Gemini's output as-is
- If the note is missing required sections, fix the prompt — do not patch the output

### 10. Tracker integrity

- Always write ALL 5 discovered topics to `covered_topics.json`, not just the top 3
- Schema: `{ "covered": [ { "topic": str, "category": str, "date": "YYYY-MM-DD" } ] }`
- Never reset or truncate the tracker — topics accumulate indefinitely
- If a topic must be re-allowed, edit the JSON in Drive manually — no code path for deletion

---

## Load on Demand Only

| File | Load when |
| --------------- | ----------------------------------------------------------- |
| `Project.md` | Unclear on spec, checking data contracts, building new feature |
| `Tasks.md` | Checking what's next, starting a new phase, updating status |
| `Instructions.md` | Writing or debugging the `write_note()` prompt |

---

## Quick Reference — Key Constants

```python
GEMINI_MODEL   = "gemini-2.0-flash"          # never change
TRACKER_FILE   = "covered_topics.json"
GEMINI_KEY     = os.environ["GEMINI_API_KEY"]
FOLDER_ID      = os.environ["GDRIVE_FOLDER_ID"]
CREDS_JSON     = json.loads(os.environ["GDRIVE_CREDENTIALS"])

DEV_FOLDER     = "02 - Development"
NOTES_FOLDER   = "01 - Notes/Atomic Notes"

DEV_CATEGORIES = {"AI", "Mobile", "Web", "DevTools", "Language"}
```

---

## Folder Routing Rule

```python
def resolve_folder(drive, root_id, category):
    subfolder = DEV_FOLDER if category in DEV_CATEGORIES else NOTES_FOLDER
    return find_file_id(drive, root_id, subfolder)
```

---

## GitHub Actions Checklist (before pushing)

- [ ] All three secrets set in repo Settings → Actions → Secrets
- [ ] `digest.py` runs locally without errors (dry run with real credentials)
- [ ] No hardcoded credentials anywhere in any file
- [ ] `requirements.txt` lists exactly: `requests`, `google-api-python-client`, `google-auth`
- [ ] `digest.yml` cron is `0 6 * * 1` and `workflow_dispatch` is enabled

---

## Error Reference

| Error | Cause | Do not suppress — let it fail |
| ----------------------- | ------------------------------------------ | ----------------------------- |
| `JSONDecodeError` | Gemini returned non-JSON | Strip fences, then let it raise |
| `403 Forbidden` (Drive) | Folder not shared with service account | Log and raise |
| `429` (Gemini) | Free tier quota hit | Log and raise |
| `KeyError` on env var | Secret not set in GitHub | Log and raise |

---

*This file is the law for every session. Read Memory.md first. Update Memory.md and Tasks.md last.*
