# DELTA Architecture

DELTA uses a pipeline architecture:

```text
Input -> Context -> Intent Detection -> Planner -> Confirmation -> Executor -> Memory -> Response
```

## Modules

- `app`: interactive CLI loop for the MVP.
- `core.assistant`: coordinates memory, LLM reasoning, intent detection, planning, and execution.
- `core.intent`: converts user text into an intent and entities.
- `core.planner`: converts an intent into executable steps.
- `core.executor`: dispatches planned steps to safe tool modules.
- `tools`: local OS, file, browser, coding, and screenshot actions.
- `memory.sqlite_store`: local persistent memory.
- `memory.extractor`: lightweight stable preference extraction.
- `memory.semantic`: optional ChromaDB semantic memory adapter.
- `llm.ollama_client`: local model integration through Ollama.
- `voice`: push-to-talk input, Whisper transcription, and TTS output adapters.
- `vision`: screenshot capture, OCR extraction, and local Ollama vision-model summaries.

## Safety Model

Each plan step carries a `requires_confirmation` flag, a risk level, and a simple argument schema. The CLI asks before executing confirmed actions and shows exact tool/action names plus arguments. Executed actions are written to a local JSONL audit log at `data/logs/actions.jsonl`.

Risk levels:

- `read-only`: reads local state or memory.
- `local-write`: creates or modifies local files or folders.
- `app-launch`: opens local applications.
- `browser`: opens or controls browser state.
- `shell`: reserved for command execution workflows.

New tools should be narrow, auditable functions rather than open-ended shell execution.

## Future Multi-Agent Shape

- Planner Agent: decomposes complex requests.
- Executor Agent: executes approved OS actions.
- Browser Agent: browser automation and web tasks.
- Coding Agent: opens projects, runs tests, diagnoses errors.
- Researcher Agent: gathers and summarizes information.
- Reviewer Agent: checks plans and outputs.
- Memory Agent: extracts stable user preferences and project facts.
