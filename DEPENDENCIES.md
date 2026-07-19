# DELTA Dependencies & API Keys

DELTA is built to be local-first, modular, and privacy-respecting. This document details its software dependencies and API integration framework.

## 1. Python Libraries

DELTA lists its requirements in `pyproject.toml` split into a core installation and optional extras.

### Core Dependencies
Installed automatically during standard `pip install -e .` setup:
- `pydantic >= 2.7.0`: Schema modeling and parsing.
- `pyautogui >= 0.9.54`: GUI control for taking screenshots.
- `pillow >= 10.0.0`: Image processing.

### Voice Extra (`[voice]`)
- `edge-tts >= 6.1.0`: Azure Edge translation Text-to-Speech (requires internet connection for conversion, fallback to pyttsx3).
- `pyttsx3 >= 2.90`: Offline local Text-to-Speech synthesizer.
- `openai-whisper >= 20231117`: Local Speech-to-Text transcription.
- `sounddevice >= 0.4.6`: Audio device interaction and microphone access.

### Vision Extra (`[vision]`)
- `pytesseract >= 0.3.10`: OCR frontend interface wrapper for Tesseract.
- `pillow >= 10.0.0`: Graphic rendering helper.

### Semantic Memory Extra (`[memory]`)
- `chromadb >= 0.5.0`: Vector database for long-term facts.
- `sentence-transformers >= 3.0.0`: Text embedding model generation.

### Browser Extra (`[browser]`)
- `playwright >= 1.45.0`: Browser driver automation.

### Development Extra (`[dev]`)
- `pytest >= 8.0.0`: Automated test framework.

---

## 2. External System Binaries

These dependencies require standalone platform installation:

* **Ollama**: External service required to host Llama 3.1 (reasoning model) and LLaVA (vision model).
* **Tesseract OCR**: Binary needed by `pytesseract` to read texts on screenshot files.
* **Playwright Browsers**: Executable binaries for Chromium, WebKit, and Firefox (installed via `playwright install`).

---

## 3. API Key Management & Extensions

Currently, **no API keys are required** to use DELTA. The system runs entirely offline/locally by default.

### Future Integrations
If the system is expanded to cloud productivity or fallback LLM providers, credentials can be added to the environment configuration:

1. **Fallback/Cloud LLM**:
   - `GROQ_API_KEY`: For fast cloud model inferences via Groq (Llama-3-70b-8192).
   - `OPENAI_API_KEY`: For standard GPT-based fallback chat or vision processing.

2. **Cloud Productivity & Emails**:
   - Google Workspace / Microsoft Graph Client ID & Secret: For synchronizing local reminders with Outlook/Google Calendars, or sending email via SMTP/Office365 APIs.

3. **Team Messaging Platforms**:
   - Slack bot token (`xoxb-...`): For posting notifications or notes to slack channels.
   - Discord webhook URL: For piping logs or activity streams.
