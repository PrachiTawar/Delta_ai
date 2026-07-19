# DELTA

Dynamic Execution & Language-aware Task Assistant is a local-first desktop AI assistant prototype. The MVP focuses on a safe command pipeline:

1. Read a natural language request.
2. Detect intent.
3. Build a small execution plan.
4. Ask for confirmation when an action touches the operating system.
5. Execute approved local actions.
6. Store useful interaction history locally.

## Current MVP

- Python package under `src/delta_ai`
- CLI chat loop with `python -m delta_ai`
- Rule-based intent detection with optional Ollama response generation
- Local SQLite memory
- Preference extraction and project-specific memory namespaces
- Safe tools for opening apps/websites, listing files, creating folders, taking screenshots, and basic system information
- Risk-labeled action plans with exact confirmation prompts
- Local JSONL action log at `data/logs/actions.jsonl`
- Voice, browser, coding, productivity, and vision modules scaffolded for incremental expansion
- Specialized agent interfaces for the long-term Planner, Researcher, Reviewer, and Coding agents
- Screen reading and screen analysis actions with OCR and local vision-model hooks

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
```

Optional local model support requires Ollama running locally:

```powershell
ollama pull llama3.1
```

## Run

```powershell
python -m delta_ai
```

Text-only voice loop, useful before installing microphone dependencies:

```powershell
python -m delta_ai --voice-text
```

Push-to-talk voice mode:

```powershell
pip install -e ".[voice]"
python -m delta_ai --voice --voice-seconds 5
```

Try:

```text
remember my favorite editor is VS Code
what do you remember about editor
my favorite terminal is Windows Terminal
open website https://example.com
list files in .
create folder notes
take screenshot
read my screen
what is on my screen
search web for local AI assistants
inspect project in .
git status in .
run tests in .
take note DELTA should stay local first
remind me to check logs tomorrow
list reminders
list notes
```

## Verify

If `pytest` is installed:

```powershell
python -m pytest
```

Without dev dependencies:

```powershell
$env:PYTHONPATH="src"
python scripts/smoke_test.py
python scripts/run_tests.py
```

## Project Layout

```text
src/delta_ai/
  app.py              CLI loop
  config.py           Settings
  core/               Orchestration, intents, planning, execution
  llm/                Ollama and fallback reasoning clients
  memory/             SQLite memory store
  tools/              Desktop/browser/file/system tools
  voice/              STT/TTS placeholders
  vision/             Screenshot/OCR placeholders
docs/
  ARCHITECTURE.md
  IMPLEMENTATION_STEPS.md
  ROADMAP.md
  SETUP_LATER.md
tests/
```

## Safety

DELTA defaults to confirmation before executing OS-affecting actions. The MVP intentionally keeps tools narrow and explicit. Broader automation should be added through reviewed tool modules with confirmation policies.
