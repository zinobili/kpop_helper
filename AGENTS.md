# AGENTS.md

Instructions for any coding agent working in this repo (Claude Code, Codex, Cursor, Copilot,
Gemini CLI, Grok CLI, ...). This file is the single source of truth: tool-specific files such as
`CLAUDE.md` only point here, so put new guidance in this file, not in them.

## Project

**Once Translator**: watch K-pop YouTube videos with Traditional Chinese (zh-TW) subtitles
translated by an LLM. See `README.md` for the user-facing docs and the architecture diagram.

- `backend/`: FastAPI server, pipeline, and CLI (Python 3.12).
  - `app/main.py`: REST API (`/process`, `/jobs/{id}`, `/glossary`, `/subtitles/...`) and the
    web dashboard (`app/static/index.html`).
  - `app/jobs.py`: background job runner (threads). `app/pipeline.py`: captions, then Whisper
    fallback, then translation, then cache.
  - `app/captions.py` (yt-dlp), `app/transcribe.py` (faster-whisper),
    `app/translate.py` (all LLM providers), `app/rate_limiter.py`, `app/glossary.py`,
    `app/cache.py` (SQLite), `app/srt_utils.py` and `app/vtt_utils.py`.
  - `app/config.py`: every env var is read here, nowhere else.
  - `cli.py`: runs the pipeline directly, without the server.
  - `tests/`: pytest, offline (no network, no API keys).
- `extension/`: Chrome MV3 extension (plain JS, no build step). It calls the backend from
  `background.js`, the service worker, so the backend needs no CORS setup.
- `docs/`: extra notes, for example `thinking-mode.md` on reasoning-token cost.
- `backlog.md`: open and finished work items.

## Commands

The dev machine is Windows; paths below use `.venv\Scripts\`. On macOS/Linux use `.venv/bin/`.

```bash
# setup (once)
cd backend
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
copy .env.example .env        # then pick TRANSLATION_PROVIDER and set its key

# tests (from backend/)
.venv\Scripts\python -m pytest tests/ -v
.venv\Scripts\python -m pytest tests/test_translate.py -v   # one file

# dev server (from backend/), then open http://127.0.0.1:8000
.venv\Scripts\uvicorn app.main:app --reload

# from the repo root instead
backend\.venv\Scripts\python -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8000

# CLI
.venv\Scripts\python cli.py "https://www.youtube.com/watch?v=<id>" [--force-stt] [--skip-translation]
```

The extension has no build or tests: load `extension/` unpacked at `chrome://extensions`.

## Working rules

- **Tests:** run the smallest relevant test file while iterating, and the full
  `pytest tests/` before calling a change done. Tests must stay offline: mock the HTTP and SDK
  calls, never hit YouTube or a real LLM.
- **Secrets:** never commit or print `backend/.env`, `backend/data/` (this holds the cache,
  glossary, audio, and `cookies.txt`, which is a live YouTube session), or API keys. All of
  these are gitignored; keep it that way.
- **Config changes:** a new env var goes in three places together: `app/config.py` (with a
  comment on why it exists and its default), `backend/.env.example`, and the README setup
  section.
- **New translation provider:** add a `_translate_batch_<name>` function in `app/translate.py`,
  route it in `_translate_batch_once` and in that function's error message, add its settings
  per the config rule above, and add it to the provider list in the README (setup, Cost, and
  the SAD diagram). Reuse `_system_prompt`, `_user_prompt`, and `_parse_json_objects` so every
  provider gets the same prompts and parsing.
- **Cache:** transcripts and translations are separate tables, and a video can have several
  translation variants (provider and model). Keep that model; don't overwrite other variants.
  Skip-translation results are never cached.
- **Comments:** the codebase explains *why* in comments (quota limits, platform quirks, and
  measured numbers). Keep that style, and keep existing comments accurate when you change code.
- **Output language:** subtitles are Traditional Chinese (zh-TW), never Simplified.
- **Docs:** user-visible behavior changes go in `README.md`. Completed backlog items get
  checked off in `backlog.md`.

## Agent-specific files

- `CLAUDE.md` imports this file for Claude Code. Other tools read `AGENTS.md` directly.
  If a tool only reads its own file name, make that file a one-line pointer to `AGENTS.md`
  instead of copying the content.
- `.claude/launch.json` is the Claude desktop app's preview config for the dev server above.
  Other agents can ignore it and use the commands in this file.
