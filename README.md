# Tech Digest Bot

Automated weekly digest: GitHub Actions → Gemini API → Google Drive (Obsidian notes).

## How it works

1. GitHub Actions triggers every Monday at 6 AM UTC
2. `digest.py` calls Gemini to discover 5 trending tech topics
3. Gemini generates 3 Obsidian-format notes with flashcards
4. Notes are saved to Google Drive (`SecondBrainObsidian/`)
5. `covered_topics.json` is updated to avoid repeats next week

## Setup

### Prerequisites

- Python 3.11+
- Google Cloud project with Drive API enabled
- Service account with Editor access to the target Drive folder
- Gemini API key (free tier)

### Local development

```bash
pip install -r requirements.txt

export GEMINI_API_KEY="your-key"
export GDRIVE_CREDENTIALS='{"type":"service_account",...}'
export GDRIVE_FOLDER_ID="your-drive-folder-id"

python digest.py
```

### GitHub Actions secrets

Add these three secrets in **Settings → Secrets and variables → Actions**:

| Secret | Value |
|---|---|
| `GEMINI_API_KEY` | Your Gemini API key |
| `GDRIVE_CREDENTIALS` | Full service account JSON (as a string) |
| `GDRIVE_FOLDER_ID` | Google Drive root folder ID |

## Drive folder structure

```
SecondBrainObsidian/
├── 02 - Development/          ← AI, Mobile, Web, DevTools, Language notes
├── 01 - Notes/Atomic Notes/   ← all other categories
└── covered_topics.json        ← run tracker (auto-managed)
```
