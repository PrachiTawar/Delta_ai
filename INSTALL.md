# DELTA Installation Guide

This guide covers installing the DELTA (Dynamic Execution & Language-aware Task Assistant) local-first MVP, system dependencies, and optional integrations.

## Prerequisites

- **Python**: Version 3.10 or higher.
- **Operating System**: Windows (primary target), macOS, or Linux.
- **Hardware (Optional)**: A GPU is recommended if running heavier local LLMs or vision models, though CPU-only mode works for light models.

---

## 1. Local Virtual Environment Setup

Begin by cloning the repository, creating a virtual environment, and upgrading standard package management utilities.

```powershell
# Create virtual environment
python -m venv .venv

# Activate virtual environment (Windows PowerShell)
.\.venv\Scripts\Activate.ps1

# Activate virtual environment (macOS/Linux)
source .venv/bin/activate

# Upgrade pip and setuptools
python -m pip install --upgrade pip setuptools
```

---

## 2. Installing DELTA Package

DELTA supports modular dependency levels so you only install what you need.

### Core Installation
Installs base OS control tools, system info utilities, SQLite storage, and the standard command loop:
```powershell
pip install -e .
```

### Dev Dependencies (Recommended)
Installs pytest and formatting utilities for testing and local validation:
```powershell
pip install -e ".[dev]"
```

### Voice Integration
Installs Whisper speech-to-text, Edge TTS / pyttsx3 voice synthesizers, and recording libraries:
```powershell
pip install -e ".[voice]"
```

### Screen Understanding & OCR
Installs libraries needed to perform OCR text extraction on screenshots:
```powershell
pip install -e ".[vision]"
```

### Semantic Memory
Installs ChromaDB vector store and sentence transformers for deep semantic memory search:
```powershell
pip install -e ".[memory]"
```

### Browser Automation
Installs Playwright and launches its browser binary installer:
```powershell
pip install -e ".[browser]"
playwright install
```

---

## 3. System-Level Dependencies

Some modules require binaries installed outside the Python environment.

### A. Tesseract OCR (For `vision` module)
To read text on screen:
1. Download the Tesseract installer for your system (e.g., [Tesseract at UB Mannheim](https://github.com/UB-Mannheim/tesseract/wiki) for Windows).
2. Install it to a local folder.
3. Ensure the installation directory is added to your system `PATH`, or configure the `TESSDATA_PREFIX` / path in your environment.

### B. Ollama (For local LLM and local vision-model features)
To run local models for reasoning and vision:
1. Download and install [Ollama](https://ollama.com).
2. Pull the default text model (Llama 3.1):
   ```powershell
   ollama pull llama3.1
   ```
3. Pull the default vision model (LLaVA):
   ```powershell
   ollama pull llava
   ```

---

## 4. Environment Variables Configuration

Configure environment variables to point DELTA to your local endpoints or select specific speech/vision/text backends.

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `OLLAMA_URL` | `http://localhost:11434` | Endpoint of the Ollama server |
| `OLLAMA_MODEL` | `llama3.1` | Local LLM used for chatbot/reasoning |
| `DELTA_VISION_MODEL` | `llava` | Local vision LLM used for screenshot analysis |
| `DELTA_WHISPER_MODEL` | `base` | Whisper model size (`tiny`, `base`, `small`, etc.) |
| `DELTA_TTS_ENGINE` | `pyttsx3` | Engine used for TTS speech generation (`pyttsx3` or `edge-tts`) |

### Example Configuration (Windows PowerShell)
```powershell
$env:OLLAMA_URL="http://localhost:11434"
$env:OLLAMA_MODEL="llama3.1"
$env:DELTA_VISION_MODEL="llava"
$env:DELTA_WHISPER_MODEL="base"
$env:DELTA_TTS_ENGINE="pyttsx3"
```
