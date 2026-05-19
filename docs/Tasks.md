# Tech Digest Bot — Tasks

> Phase-by-phase implementation plan derived from Project.md.
> Status: `[ ]` todo · `[x]` done · `[-]` in progress · `[~]` skipped/deferred

---

## Phase 1 — Repository & Environment Setup

- [-] Create GitHub repository (`tech-digest-bot`)
- [x] Add `requirements.txt` with `requests`, `google-api-python-client`, `google-auth`
- [x] Add `.gitignore` (exclude `*.json` credential files, `__pycache__`, `.env`)
- [x] Create placeholder `digest.py` (empty main guard)
- [x] Create placeholder `README.md` with setup instructions skeleton

---

## Phase 2 — Google Cloud & Drive Setup

- [ ] Create a Google Cloud project
- [ ] Enable Google Drive API in the project
- [ ] Create a Service Account with Editor role
- [ ] Download service account JSON key file
- [ ] Create the target Drive folder (`SecondBrainObsidian/`)
- [ ] Create sub-folder `02 - Development/` inside the root folder
- [ ] Create sub-folder `01 - Notes/Atomic Notes/` inside the root folder
- [ ] Share both sub-folders with the service account email (Editor permission)
- [ ] Record the root folder ID (from the Drive URL)

---

## Phase 3 — GitHub Actions Workflow

- [ ] Create `.github/workflows/digest.yml`
- [ ] Set cron schedule: `0 6 * * 1` (every Monday 6 AM UTC)
- [ ] Enable `workflow_dispatch` for manual triggers
- [ ] Configure job: `ubuntu-latest`, Python `3.11`
- [ ] Add steps: checkout → setup-python → pip install → run `digest.py`
- [ ] Inject secrets as env vars: `GEMINI_API_KEY`, `GDRIVE_CREDENTIALS`, `GDRIVE_FOLDER_ID`
- [ ] Add all three secrets in GitHub repo settings

---

## Phase 4 — Google Drive Integration (`digest.py`)

- [ ] Implement `get_drive()` — authenticate via service account JSON from env, return Drive API client
- [ ] Implement `find_file_id(drive, parent_id, name)` — list files in a folder, return ID if found or `None`
- [ ] Implement `download_json(drive, folder_id, filename)` — download file content, parse JSON; return `{}` if not found
- [ ] Implement `upload_json(drive, folder_id, filename, data)` — serialize + upload/update JSON file on Drive
- [ ] Implement `upload_markdown(drive, folder_id, filename, content)` — upload/update `.md` file; upsert by checking existing file ID first
- [ ] Test Drive functions locally with a test file before wiring to Gemini

---

## Phase 5 — History Tracker Logic

- [ ] On script start: call `download_json()` to fetch `covered_topics.json` from Drive
- [ ] Parse `covered` array → extract list of topic name strings → `already_covered`
- [ ] Handle first-run case: if file absent, use empty list `[]`
- [ ] After all notes are saved: append all 5 new topics to `covered` array with today's date
- [ ] Call `upload_json()` to overwrite `covered_topics.json` on Drive

---

## Phase 6 — Topic Discovery (`discover_topics`)

- [ ] Implement `discover_topics(already_covered: list[str]) -> dict`
- [ ] Build prompt string with today's date and the full skip list of covered topic names
- [ ] Set search focus areas in prompt: AI/ML, Flutter/mobile, web frameworks, developer tools, programming languages, new SDKs
- [ ] Set ranking criteria in prompt: novelty, learning value, community buzz
- [ ] Instruct Gemini to return structured JSON with exactly 5 topics (`top5` array)
- [ ] Enable Google Search grounding tool in the Gemini API call
- [ ] Strip markdown code fences from response: `re.sub(r"```(?:json)?|```", "", raw).strip()`
- [ ] Parse and validate JSON; raise `JSONDecodeError` on failure (let the run fail with a clear log)
- [ ] Confirm output schema: `rank`, `topic`, `category`, `reason` per item

---

## Phase 7 — Note Generation (`write_note`)

- [ ] Read `Instructions.md` content at script start (or embed as a constant string)
- [ ] Implement `write_note(topic: dict) -> str`
- [ ] Build prompt: include `Instructions.md` as context, topic name, category, today's date
- [ ] Enable Google Search grounding for deep, implementation-level content retrieval
- [ ] Instruct Gemini to produce a claim-based declarative title first
- [ ] Enforce note structure in prompt: all required sections (Write From Memory, Mechanism, Flashcards, Exploration block, Spaced Review Log, etc.)
- [ ] Enforce flashcard rules in prompt: min 3 per concept (T1/T2/T3), max 15 total, interleaved, no "What is X?" definition cards
- [ ] Return complete markdown string (no post-processing needed)

---

## Phase 8 — Folder Routing & Upload

- [ ] Define category → sub-folder mapping:
  - `AI`, `Mobile`, `Web`, `DevTools`, `Language` → `02 - Development/`
  - All others / unknown → `01 - Notes/Atomic Notes/`
- [ ] Implement `resolve_folder(drive, root_id, category) -> str` using `find_file_id()`
- [ ] Loop over top-3 topics: call `write_note()` → resolve folder → call `upload_markdown()`
- [ ] Use exact claim-based title from note YAML frontmatter as the filename (+ `.md`)
- [ ] Log each upload: topic name, folder, file ID

---

## Phase 9 — End-to-End Wiring (`main`)

- [ ] Wire all phases into a `main()` function with clear step comments
- [ ] Step 1: authenticate Drive
- [ ] Step 2: download `covered_topics.json`
- [ ] Step 3: call `discover_topics(already_covered)`
- [ ] Step 4: generate and upload notes for `top5[0:3]`
- [ ] Step 5: append all 5 topics to tracker → upload JSON
- [ ] Add `if __name__ == "__main__": main()` guard
- [ ] Verify the full script runs locally end-to-end with real credentials (dry run)

---

## Phase 10 — Error Handling & Resilience

- [ ] Wrap Gemini HTTP calls with `r.raise_for_status()` — propagate `429` and `5xx` clearly
- [ ] Wrap `json.loads()` in try/except `JSONDecodeError` with a descriptive log
- [ ] Handle Drive `403 Forbidden` — log clear message about folder sharing
- [ ] Handle first-run missing `covered_topics.json` gracefully (already in Phase 5)
- [ ] Handle same-day re-run: upsert logic in `upload_markdown()` and `upload_json()` (already in Phase 4)
- [ ] Do not silently swallow exceptions — let GitHub Actions log them as failures

---

## Phase 11 — Validation & Launch

- [ ] Push all files to GitHub
- [ ] Confirm all three secrets are set in GitHub → Settings → Actions → Secrets
- [ ] Trigger first run manually via `workflow_dispatch`
- [ ] Verify GitHub Actions log: all steps pass, no errors
- [ ] Open Drive folder — confirm `covered_topics.json` was created with 5 entries
- [ ] Open Drive `02 - Development/` — confirm 3 `.md` notes were created
- [ ] Open one note — verify YAML frontmatter, all sections, flashcards, exploration block are present
- [ ] Wait for next scheduled run (following Monday) — confirm it runs without manual trigger
- [ ] Confirm new run skips previous topics

---

## Phase 12 — Optional Extensions (Backlog)

- [ ] Add Telegram notification after each successful run (Bot API)
- [ ] Add email notification via Gmail SMTP
- [ ] Add custom topic domain filtering (e.g., Flutter-only mode)
- [ ] Add Bengali language mode (`"Write the entire note in Bengali."`)
- [ ] Move tracker storage to GitHub repo (commit JSON back via GitHub API) — removes Drive dependency for tracker
- [ ] Split into parallel workflow jobs (one per category: AI, Mobile, Web)
- [ ] Add monthly summary note (last run of the month generates a recap from tracker JSON)

---

*Update status markers as work progresses. Move items to done `[x]` immediately when complete.*
