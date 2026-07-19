# DELTA Implementation Steps

## Step 1: Foundation

Status: done

- Python package scaffold
- CLI assistant loop
- Intent detector
- Planner and executor
- SQLite memory
- Ollama client with standard-library HTTP
- File, browser, desktop, system, and screenshot tools
- Smoke tests

## Step 2: Safer Action Layer

Status: done

- Add action schemas for every tool
- Add risk levels: read-only, local-write, app-launch, browser, shell
- Add confirmation prompts that show exact action arguments
- Add execution logs

Implementation notes:

- `PlanStep` now carries `risk`, `schema`, and an `action_id`.
- Confirmations render exact tool/action names, risk levels, and arguments.
- Executed actions are logged to `data/logs/actions.jsonl`.
- The executor validates required arguments before dispatch.

## Step 3: Voice Loop

Status: done

- Add push-to-talk mode
- Integrate Whisper speech-to-text
- Integrate Edge TTS or pyttsx3
- Add wake-word mode only after the manual loop works reliably

Implementation notes:

- `python -m delta_ai --voice-text` runs the voice loop with typed input/output.
- `python -m delta_ai --voice --voice-seconds 5` records one utterance at a time.
- Whisper is loaded lazily only when transcription is needed.
- `pyttsx3` speaks responses when available; `edge-tts` can save and play generated audio files.
- The voice loop reuses the same assistant, confirmation, and audit logging pipeline as text mode.

## Step 4: Screen Understanding

Status: done

- Add screenshot capture review
- Add OCR through Tesseract
- Add LLaVA or other local vision model adapter
- Feed screen summaries into the planner

Implementation notes:

- `read my screen` captures the screen and extracts visible text through Tesseract when available.
- `what is on my screen` captures the screen and asks a local Ollama vision model such as LLaVA when available.
- If OCR or the vision model is not installed, DELTA returns a useful setup message instead of crashing.
- Screen actions reuse the same confirmation and audit logging flow as other local actions.

## Step 5: Browser And Coding Agents

Status: done

- Add Playwright browser adapter
- Add browser task plans
- Add project runner and test runner
- Add Git helper with approval gates

Implementation notes:

- `search web for ...` opens a browser search after confirmation.
- A Playwright availability adapter is present for later browser automation.
- `inspect project in ...` summarizes project markers and top-level files.
- `git status in ...` runs a narrow Git status check.
- `run tests in ...` detects common project test commands and requires shell-risk confirmation.

## Step 6: Long-Term Memory

Status: done

- Add memory extraction rules
- Add ChromaDB semantic search
- Add user preference profiles
- Add project-specific memory namespaces

Implementation notes:

- SQLite memories now support namespaces and memory kinds.
- Preference extraction captures simple stable facts such as `my editor is VS Code`.
- Preferences are stored in a dedicated upsert table and mirrored into memory recall.
- Project facts are stored under `project:<absolute-path>` namespaces.
- ChromaDB semantic memory has a dependency-check adapter ready for later installation.

## Step 7: Productivity Integrations

Status: done

- Add reminders
- Add notes
- Add email/calendar adapter interfaces
- Add API-key/OAuth setup only when cloud productivity actions are implemented

Implementation notes:

- `remind me to ...` creates local SQLite reminders after confirmation.
- `list reminders` shows active local reminders.
- `take note ...` saves local notes after confirmation.
- `list notes` shows recent local notes.
- Email and calendar adapters currently report setup status only; no cloud keys are required yet.

## Step 8: Final Hardening

Status: done

- Add install guide
- Add manual test checklist
- Add CLI examples for every capability
- Add final API-key/dependency summary
