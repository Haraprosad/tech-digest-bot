# Tech Digest Bot — Project Source of Truth

> Version 1.0 · Last updated: 2026-05-19
> Auto-curated weekly tech learning digest, saved as Obsidian markdown to Google Drive.

---

## Table of Contents

- [Tech Digest Bot — Project Source of Truth](#tech-digest-bot--project-source-of-truth)
  - [Table of Contents](#table-of-contents)
  - [1. Project Overview](#1-project-overview)
  - [2. Architecture](#2-architecture)
  - [3. Technology Stack](#3-technology-stack)
  - [4. Repository Structure](#4-repository-structure)
    - [requirements.txt](#requirementstxt)
    - [No other dependencies needed.](#no-other-dependencies-needed)
  - [5. Data Flow](#5-data-flow)
  - [6. Core Components](#6-core-components)
    - [6.1 Scheduler — GitHub Actions](#61-scheduler--github-actions)
    - [6.2 Topic Discovery — Gemini + Google Search](#62-topic-discovery--gemini--google-search)
    - [6.3 Topic Ranking \& Prioritization](#63-topic-ranking--prioritization)
    - [6.4 Note Generation](#64-note-generation)
    - [6.5 History Tracker](#65-history-tracker)
    - [6.6 Google Drive Integration](#66-google-drive-integration)
  - [7. Output: Obsidian Note Format](#7-output-obsidian-note-format)
  - [8. Tracker JSON Format](#8-tracker-json-format)
  - [9. Configuration Reference](#9-configuration-reference)
  - [10. GitHub Secrets Reference](#10-github-secrets-reference)
  - [11. Free Tier Limits](#11-free-tier-limits)
  - [12. Error Handling](#12-error-handling)
  - [13. Extending the Project](#13-extending-the-project)
    - [Add Telegram / Email notification](#add-telegram--email-notification)
    - [Add custom topic domains](#add-custom-topic-domains)
    - [Change note language](#change-note-language)
    - [Store tracker in GitHub (instead of Drive)](#store-tracker-in-github-instead-of-drive)
    - [Run multiple digests in parallel](#run-multiple-digests-in-parallel)
    - [Add a weekly summary note](#add-a-weekly-summary-note)

---

## 1. Project Overview

**Tech Digest Bot** is a fully automated, zero-cost system that:

- Runs on a configurable schedule (daily, weekly, etc.)
- Searches the live internet for the **top 5 trending tech learning topics** right now
- Skips any topic that was covered in a previous run
- Selects and ranks the **top 3** by novelty, learning value, and community buzz
- Generates a **structured Obsidian markdown note** with deep content for each topic
- Saves the note to a **Google Drive folder** that syncs to your Obsidian vault
- Updates a **persistent JSON tracker** so no topic is ever repeated

**Target audience:** Developers who want a personal, always-fresh learning digest without manually browsing the web.

**Cost:** $0 — uses only free tiers of Gemini API, GitHub Actions, and Google Drive.

---

## 2. Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     GitHub Actions                          │
│             (Cron scheduler — free tier)                    │
└────────────────────────┬────────────────────────────────────┘
                         │ trigger
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    digest.py                                │
│                                                             │
│  1. Download covered_topics.json from Drive                 │
│  2. Call Gemini → discover top 5 (skip covered)            │
│  3. Call Gemini → write full note for top 3                │
│  4. Upload note .md to Drive                               │
│  5. Append all 5 topics to tracker → upload JSON           │
└──────┬─────────────────────────────────────────────────────┘
       │                            │
       ▼                            ▼
┌─────────────┐            ┌────────────────────┐
│ Gemini API  │            │  Google Drive API   │
│ 2.0 Flash   │            │                     │
│ + Google    │            │  covered_topics.json│
│   Search    │            │  YYYY-MM-DD-tech-   │
│  grounding  │            │    digest.md        │
└─────────────┘            └────────────────────┘
```

---

## 3. Technology Stack

| Layer | Tool | Why |
|---|---|---|
| Scheduler | GitHub Actions | Free cron, no server needed |
| AI + Web Search | Gemini 2.0 Flash | Built-in Google Search grounding, free tier |
| Storage | Google Drive API v3 | 15 GB free, syncs to Obsidian |
| Language | Python 3.11 | Simple, well-supported in GitHub Actions |
| Auth | Google Service Account | Headless — no user login required |
| Note format | Obsidian Markdown | YAML frontmatter + structured sections |
| History | JSON file on Drive | Persistent across runs, no database needed |

---

## 4. Repository Structure

```
tech-digest-bot/
│
├── .github/
│   └── workflows/
│       └── digest.yml          # GitHub Actions cron workflow
│
├── digest.py                   # Main script (single file)
├── requirements.txt            # Python dependencies
└── README.md                   # Setup instructions
```

### requirements.txt

```
requests
google-api-python-client
google-auth
```

### No other dependencies needed.
- `requests` — Gemini API HTTP calls
- `google-api-python-client` — Drive API
- `google-auth` — Service account authentication

---

## 5. Data Flow

```
START
  │
  ├─── 1. GitHub Actions triggers digest.py on cron schedule
  │
  ├─── 2. Script authenticates to Google Drive via service account
  │
  ├─── 3. Download covered_topics.json from Drive
  │         → If file doesn't exist (first run): use empty list
  │         → Extract list of all previously covered topic names
  │
  ├─── 4. GEMINI CALL 1: Topic Discovery
  │         → Prompt includes: today's date, skip list of covered topics
  │         → Gemini uses Google Search grounding to find live trending topics
  │         → Returns: JSON with top 5 ranked topics (name, category, reason)
  │         → Parse and validate JSON response
  │
  ├─── 5. GEMINI CALLS 2–4: Note Generation (one call per top-3 topic)
  │         → Each call generates ONE full Obsidian note for ONE topic
  │         → Note format: Instructions.md (learning-science format with flashcards)
  │         → Gemini searches for deep, implementation-level info on each topic
  │         → Returns: complete markdown string for that topic
  │
  ├─── 6. Upload each note to Drive (3 uploads)
  │         → Filename: exact claim-based title + .md
  │         → Folder routing by category (see §6.6)
  │
  ├─── 7. Update covered_topics.json
  │         → Append ALL 5 topics from this run (not just top 3)
  │         → Re-upload JSON to Drive (overwrite previous version)
  │
  └─── END
```

---

## 6. Core Components

### 6.1 Scheduler — GitHub Actions

**File:** `.github/workflows/digest.yml`

**Purpose:** Trigger the Python script automatically on a schedule without any always-on server.

**Default schedule:** Every Monday at 6:00 AM UTC.

**Configurable cron examples:**

| Schedule | Cron expression |
|---|---|
| Every Monday 6 AM UTC | `0 6 * * 1` |
| Every day 7 AM UTC | `0 7 * * *` |
| Every Sunday 8 AM UTC | `0 8 * * 0` |
| Mon + Thu 6 AM UTC | `0 6 * * 1,4` |

**Manual trigger:** `workflow_dispatch` is enabled — you can run it anytime from the GitHub Actions UI without waiting for the schedule.

**Runtime environment:**
- OS: `ubuntu-latest`
- Python: `3.11`
- All secrets injected as environment variables

**Full workflow file:**

```yaml
name: Tech Digest Bot

on:
  schedule:
    - cron: '0 6 * * 1'
  workflow_dispatch:

jobs:
  generate-digest:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Run digest bot
        env:
          GEMINI_API_KEY:     ${{ secrets.GEMINI_API_KEY }}
          GDRIVE_CREDENTIALS: ${{ secrets.GDRIVE_CREDENTIALS }}
          GDRIVE_FOLDER_ID:   ${{ secrets.GDRIVE_FOLDER_ID }}
        run: python digest.py
```

---

### 6.2 Topic Discovery — Gemini + Google Search

**Function:** `discover_topics(already_covered: list[str]) -> dict`

**What it does:**
- Sends a single prompt to Gemini 2.0 Flash
- The prompt contains today's date and the full list of already-covered topics
- Gemini uses its built-in Google Search grounding tool to search the live web
- Returns a structured JSON object (not free text) with the top 5 topics

**Search focus areas Gemini is instructed to search:**
- AI / ML new model releases and tools
- Flutter / mobile development updates
- Web framework releases (Next.js, Vite, Nuxt, etc.)
- Developer tools and CLIs
- Programming language updates
- New libraries or SDKs released this week/month

**Ranking criteria Gemini is given:**
1. Novelty — how new is it? Priority to things released this week or month
2. Learning value — is it a practical, learnable skill?
3. Community buzz — GitHub activity, developer discussions, release announcements

**Skip mechanism:** The already-covered topic names are injected directly into the prompt as an explicit skip list. Gemini is instructed not to include any of them in its results.

**Output format (JSON):**

```json
{
  "top5": [
    {"rank": 1, "topic": "Topic name", "category": "AI", "reason": "one sentence"},
    {"rank": 2, "topic": "Topic name", "category": "Mobile", "reason": "one sentence"},
    {"rank": 3, "topic": "Topic name", "category": "Web", "reason": "one sentence"},
    {"rank": 4, "topic": "Topic name", "category": "DevTools", "reason": "one sentence"},
    {"rank": 5, "topic": "Topic name", "category": "Language", "reason": "one sentence"}
  ]
}
```

**Category values:** `AI` · `Mobile` · `Web` · `DevTools` · `Language`

**JSON safety:** The raw Gemini response is cleaned of any accidental markdown code fences before parsing with `re.sub(r"```(?:json)?|```", "", raw).strip()`.

---

### 6.3 Topic Ranking & Prioritization

**This is handled inside the `discover_topics()` prompt** — Gemini returns results already ranked 1–5. The script then:

- Takes `top5[0:3]` → the 3 topics that get full notes written
- Takes `top5[3:5]` → the 2 topics that appear in the "Also spotted" section

No separate ranking step is needed because Gemini does it during discovery.

---

### 6.4 Note Generation

**Function:** `write_note(topic: dict) -> str`

**What it does:**
- Called once per top-3 topic (3 separate Gemini calls per run)
- Each call generates ONE complete, standalone Obsidian note for ONE topic
- Gemini uses Google Search grounding to find deep, implementation-level content
- Returns the complete markdown string for that topic

**Note format:** Every note strictly follows the structure defined in `Instructions.md` — the full learning-science format with embedded spaced-repetition flashcards. Key requirements:

| Requirement | Detail |
|---|---|
| Title | Claim-based declarative sentence (not a noun/topic label) |
| Frontmatter | `title`, `date`, `tags`, `topic`, `source` |
| Learning sections | Write From Memory, What I Actually Understand, Plain-Language Explanation, How It Works, Elaborative Interrogation, Connections, How I Will Apply This, Open Questions, Spaced Review Log |
| Exploration block | ONE block per note — scenario → problem → guide → challenge |
| Flashcards | Minimum 3 per concept (T1/T2/T3), interleaved, max 15 total |
| Depth | Senior-expert level — specific numbers, studies, mechanisms. Not a Wikipedia summary |

**Gemini prompt strategy:**
- Pass `Instructions.md` content as the system/context for the note generation call
- Include the topic name, category, and today's date
- Enable Google Search grounding so Gemini finds current, accurate details
- Instruct Gemini to produce a claim-based title before anything else

**Topics 4 & 5:** Tracked in `covered_topics.json` to prevent repeats, but no note is generated for them.

---

### 6.5 History Tracker

**File on Drive:** `covered_topics.json`

**Purpose:** Persistent memory across all runs. Prevents any topic from being written about twice.

**What gets tracked:** ALL 5 topics discovered each run (not just the top 3). This means even "also spotted" topics won't reappear in future runs.

**Lifecycle:**
1. At start of run → downloaded from Drive (or empty `{}` on first run)
2. Covered topic names extracted → passed to Gemini's skip list
3. After note is saved → all 5 new topics appended to the list
4. Updated JSON re-uploaded to Drive (overwrites previous version)

**No cleanup / expiry:** Topics stay in the tracker indefinitely. If you want to allow a topic to repeat after a long time (e.g., major version 2.0 of something), manually edit the JSON in Drive and remove that entry.

---

### 6.6 Google Drive Integration

**Functions:** `get_drive()` · `find_file_id()` · `download_json()` · `upload_json()` · `upload_markdown()`

**Auth method:** Google Service Account — no user login, no OAuth browser flow. Fully headless and automatable.

**Drive folder structure:**

```
SecondBrainObsidian/
  ├── 02 - Development/               ← tech topics (AI, Mobile, Web, DevTools, Language)
  │     ├── covered_topics.json       ← persistent history tracker
  │     ├── [Claim-based title A].md
  │     ├── [Claim-based title B].md
  │     └── ...
  └── 01 - Notes/Atomic Notes/        ← learning science, psychology, philosophy
        └── [Claim-based title C].md
```

**Folder routing by category:**

| Category | Drive folder |
|---|---|
| AI · Mobile · Web · DevTools · Language | `SecondBrainObsidian/02 - Development/` |
| Learning science · psychology · habits | `SecondBrainObsidian/01 - Notes/Atomic Notes/` |
| Anything else / uncertain | `SecondBrainObsidian/01 - Notes/Atomic Notes/` |

The `GDRIVE_FOLDER_ID` secret points to the root `SecondBrainObsidian/` folder. The script resolves sub-folder IDs dynamically using `find_file_id()`.

**File naming convention:** Exact claim-based title from the note + `.md`
Example: `Python's GIL prevents true parallelism but not concurrency.md`

**Upsert behavior:** `upload_markdown()` checks if a file with the same name already exists before uploading:

- If it exists → update in place (preserves the same file ID)
- If it doesn't exist → create new

This prevents duplicate files if the script is re-run for the same topic.

---

## 7. Output: Obsidian Note Format

Each run produces **3 separate notes** — one per top-ranked topic. Every note strictly follows the `Instructions.md` learning-science format. Below is the skeleton; full section specs are in `Instructions.md`.

```markdown
---
title: [Claim-based declarative sentence — the core insight, not a topic noun]
date: YYYY-MM-DD
tags:
  - permanent
  - [one specific lowercase topic tag, e.g: react, typescript, system-design]
topic: [Short display name, e.g: React, TypeScript, System Design]
source: [Full citation or URL]
---

# [SAME CLAIM-BASED TITLE]

---

> [!warning] Generation rule — do this first, every time
> Close this note. Write from memory everything you know about [TOPIC]…

---

## ✍️ Write From Memory First
## 📖 What I Actually Understand
## 🧒 Plain-Language Explanation
## ⚙️ How It Works — The Mechanism
## ❓ Elaborative Interrogation
## 🔗 Connections — Generate, Don't Read
## 💡 How I Will Apply This
## ❓ Open Questions

## 🔁 Spaced Review Log

- [ ] Day 1:     YYYY-MM-DD
- [ ] Week 1:    YYYY-MM-DD
- [ ] Month 1:   YYYY-MM-DD
- [ ] Quarter 1: YYYY-MM-DD

---

## 🔬 Exploration

concept: [concept-slug]

===STEP: scenario===
===STEP: problem===
===STEP: guide===
===STEP: challenge===

---

## ⚡ Flashcards

[T1] [intuition] …  #flashcard
[T1] [cloze] … {{blank}} …  #flashcard
[T2] [standard] …  #flashcard
[T3] [standard] …  #flashcard
…
```

**YAML front matter fields:**

| Field | Value | Purpose |
|---|---|---|
| `title` | Claim-based sentence | Obsidian title property; used as filename |
| `date` | `YYYY-MM-DD` | Obsidian date property |
| `tags` | `permanent` + topic tag | Obsidian tag search |
| `topic` | Short display name | Concept Snap display label |
| `source` | Full citation or URL | Sourcing and attribution |

**Flashcard rules (enforced in prompt):**

- Minimum 3 cards per concept: one `[T1]`, one `[T2]`, one `[T3]`
- Maximum 15 cards total per note
- Cards written in interleaved order across concepts — never blocked
- No `"What is X?" → "X is Y"` definition cards
- Every card must require reconstruction of a mechanism, number, or causal chain

---

## 8. Tracker JSON Format

**File:** `covered_topics.json` (lives in the same Drive folder as notes)

```json
{
  "covered": [
    {
      "topic": "Gemini 2.5 Pro Deep Think",
      "category": "AI",
      "date": "2026-05-12"
    },
    {
      "topic": "Flutter 3.22 Impeller",
      "category": "Mobile",
      "date": "2026-05-12"
    },
    {
      "topic": "Bun 2.0",
      "category": "DevTools",
      "date": "2026-05-12"
    },
    {
      "topic": "LangGraph Studio",
      "category": "AI",
      "date": "2026-05-12"
    },
    {
      "topic": "Vite 6",
      "category": "Web",
      "date": "2026-05-12"
    }
  ]
}
```

**Schema:**

| Field | Type | Description |
|---|---|---|
| `covered` | array | All topics ever covered across all runs |
| `covered[].topic` | string | Exact topic name as returned by Gemini |
| `covered[].category` | string | AI / Mobile / Web / DevTools / Language |
| `covered[].date` | string | `YYYY-MM-DD` — the run date when it was covered |

---

## 9. Configuration Reference

All configuration lives in `digest.py` at the top of the file. No separate config file.

| Variable | Default | Description |
|---|---|---|
| `GEMINI_MODEL` | `gemini-2.0-flash` | Gemini model to use |
| `TRACKER_FILE` | `covered_topics.json` | Filename of the history tracker on Drive |
| `GEMINI_KEY` | from env | Gemini API key |
| `FOLDER_ID` | from env | Google Drive folder ID |
| `CREDS_JSON` | from env | Service account JSON (parsed) |

**To change the Gemini model:** Replace `gemini-2.0-flash` with `gemini-1.5-flash` (same free tier, slightly older). Do not use Pro models — they have a much lower free-tier limit.

**To change the search focus areas:** Edit the topic domain instructions inside the `discover_topics()` prompt string. Currently set to: AI/ML, Flutter/mobile, web frameworks, developer tools, programming languages, new SDKs.

---

## 10. GitHub Secrets Reference

Go to: `Repository → Settings → Secrets and variables → Actions → New repository secret`

| Secret name | What to put in it |
|---|---|
| `GEMINI_API_KEY` | Your Gemini API key from aistudio.google.com |
| `GDRIVE_CREDENTIALS` | The entire contents of your service account JSON file (paste as-is) |
| `GDRIVE_FOLDER_ID` | The folder ID from your Google Drive folder URL — the long string after `/folders/` |

**How to get the folder ID:** Open your Drive folder in a browser. The URL looks like `https://drive.google.com/drive/folders/1aBcDeFgHiJkLmNoPqRsTuVwXyZ`. The folder ID is `1aBcDeFgHiJkLmNoPqRsTuVwXyZ`.

**How to share the folder with the service account:**
1. Open the Drive folder
2. Click Share
3. Paste the service account email (format: `name@project-id.iam.gserviceaccount.com`)
4. Set permission to **Editor**
5. Click Send (ignore the "no Google account" warning)

---

## 11. Free Tier Limits

| Service | Free allowance | This project's usage per run |
|---|---|---|
| GitHub Actions | 2,000 min/month (private repo) | ~2–3 min per run |
| Gemini 2.0 Flash | 1,500 requests/day, 15 RPM | 2 requests per run |
| Google Drive API | Unlimited API calls | ~4–5 calls per run |
| Google Drive Storage | 15 GB | ~5–10 KB per note |

**Headroom calculation (weekly schedule):**
- 4 runs/month × 3 min = 12 GitHub minutes (out of 2,000)
- 4 runs/month × 2 Gemini calls = 8 requests (out of ~45,000/month)
- Well within all free limits — there is no realistic scenario where this project exceeds them.

---

## 12. Error Handling

| Failure point | What happens |
|---|---|
| Gemini returns non-JSON in discovery step | `re.sub` strips fences, `json.loads` raises `JSONDecodeError` — run fails with a clear error log in GitHub Actions |
| Drive folder not shared with service account | `403 Forbidden` from Drive API — check folder sharing in Drive |
| `covered_topics.json` not found on first run | `download_json()` returns `{}` — treated as empty history, run continues normally |
| Gemini API quota exceeded | `429` HTTP error from `r.raise_for_status()` — run fails, try again later |
| Same-day re-run | `upload_markdown()` and `upload_json()` check for existing file ID and update in place — no duplicates |
| Topic still appears despite being in skip list | Gemini occasionally ignores skip instructions for very broad/generic topics. If this happens, the tracker still records it, so the next run will try to skip it again. |

---

## 13. Extending the Project

### Add Telegram / Email notification
After `upload_markdown()` succeeds, send a message via Telegram Bot API or Gmail SMTP with the note title and top 3 topics.

### Add custom topic domains
Edit the search focus area in the `discover_topics()` prompt. Example — to focus only on Flutter and Dart:
```
Focus ONLY on: Flutter, Dart, mobile development for Android and iOS.
```

### Change note language
Add to the `write_note()` prompt: `"Write the entire note in Bengali."` — Gemini supports it natively.

### Store tracker in GitHub (instead of Drive)
Use the GitHub API to commit `covered_topics.json` back to the repo after each run. Keeps everything inside GitHub, no Drive dependency for the tracker.

### Run multiple digests in parallel
Create separate workflow jobs — one for AI topics, one for mobile, one for web — each with its own tracker file and Drive folder, pointed at different Obsidian vault subfolders.

### Add a weekly summary note
On the last run of the month, generate an extra note that summarizes all topics covered that month using the tracker JSON as input.

---

*This document is the single source of truth for the Tech Digest Bot project.*
*Update this file whenever you change behaviour, prompts, or structure in the codebase.*