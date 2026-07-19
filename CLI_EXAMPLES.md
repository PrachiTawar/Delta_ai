# DELTA CLI Examples

This document lists exact console inputs and outputs for every supported command in the DELTA MVP CLI.

---

## 1. Local Memory

### Storing memories
* **Input**: `remember my favorite editor is VS Code`
* **Output**: `delta> I stored that in local memory.`

### Recalling memories
* **Input**: `what do you remember about editor`
* **Output**:
  ```text
  delta> - favorite editor is VS Code
  ```

---

## 2. Browser Operations

### Opening a Website
* **Input**: `open website https://example.com`
* **Output**:
  ```text
  delta> PENDING ACTION PLAN:
  1. browser.open_url [browser] - Open a website.
     Arguments: url='https://example.com'

  Approve this exact action plan? [y/N] y
  delta> Opened https://example.com
  ```

### Performing a Web Search
* **Input**: `search web for local AI assistants`
* **Output**:
  ```text
  delta> PENDING ACTION PLAN:
  1. browser.search_web [browser] - Open a web search.
     Arguments: query='local AI assistants', url='https://www.google.com/search?q=local+AI+assistants'

  Approve this exact action plan? [y/N] y
  delta> Opened search for "local AI assistants"
  ```

---

## 3. Desktop and System Information

### Opening Applications
* **Input**: `open app notepad`
* **Output**:
  ```text
  delta> PENDING ACTION PLAN:
  1. desktop.open_app [app-launch] - Open a desktop application.
     Arguments: app_name='notepad'

  Approve this exact action plan? [y/N] y
  delta> Launched notepad
  ```

### Retrieving System Details
* **Input**: `system info`
* **Output**:
  ```text
  delta> Platform: Windows-10-...
  Python Version: 3.11...
  Host Name: USER-PC
  ```

---

## 4. File Operations

### Listing Files
* **Input**: `list files in docs`
* **Output**:
  ```text
  delta> - ARCHITECTURE.md (2047 bytes)
  - IMPLEMENTATION_STEPS.md (3943 bytes)
  - ROADMAP.md (814 bytes)
  - SETUP_LATER.md (2019 bytes)
  ```

### Creating Folders
* **Input**: `create folder notes`
* **Output**:
  ```text
  delta> PENDING ACTION PLAN:
  1. files.create_folder [local-write] - Create a folder.
     Arguments: path='notes'

  Approve this exact action plan? [y/N] y
  delta> Folder created at notes
  ```

---

## 5. Screen OCR & Vision

### Screenshot
* **Input**: `take screenshot`
* **Output**:
  ```text
  delta> PENDING ACTION PLAN:
  1. vision.take_screenshot [read-only] - Capture the current screen.
     Arguments: {}

  Approve this exact action plan? [y/N] y
  delta> Screenshot saved to data\screenshots\screenshot_20260719_150000.png (1920x1080)
  ```

### OCR Screen Reading
* **Input**: `read my screen`
* **Output**:
  ```text
  delta> PENDING ACTION PLAN:
  1. vision.read_screen [read-only] - Capture the screen and extract visible text.
     Arguments: {}

  Approve this exact action plan? [y/N] y
  delta> Visible Screen Text (1920x1080):
  ---
  DELTA is online. Type 'exit' to stop.
  you> read my screen
  ---
  ```

### Screen Scene Summary
* **Input**: `what is on my screen`
* **Output**:
  ```text
  delta> PENDING ACTION PLAN:
  1. vision.analyze_screen [read-only] - Capture and summarize the current screen.
     Arguments: {}

  Approve this exact action plan? [y/N] y
  delta> Screen analysis: The user is currently interacting with the Windows PowerShell terminal, editing a document.
  ```

---

## 6. Coding workflows

### Inspecting Projects
* **Input**: `inspect project in .`
* **Output**:
  ```text
  delta> Project path: C:\Users\user\OneDrive\Desktop\delta_ai
  Detected: Python project (pyproject.toml)
  Top-level folders: src, tests, docs, scripts
  ```

### Git Status Checks
* **Input**: `git status in .`
* **Output**:
  ```text
  delta> On branch main
  Your branch is up to date.
  nothing to commit, working tree clean
  ```

### Running Test Command
* **Input**: `run tests in .`
* **Output**:
  ```text
  delta> PENDING ACTION PLAN:
  1. coding.run_tests [shell] - Run the project's test command.
     Arguments: path='.'

  Approve this exact action plan? [y/N] y
  delta> Output from: pytest
  =================== 29 passed ===================
  ```

---

## 7. Productivity Integrations

### Creating Reminders
* **Input**: `remind me to check logs tomorrow`
* **Output**:
  ```text
  delta> PENDING ACTION PLAN:
  1. productivity.create_reminder [local-write] - Create a local reminder.
     Arguments: due_text='tomorrow', title='check logs'

  Approve this exact action plan? [y/N] y
  delta> Reminder "check logs" created for tomorrow.
  ```

### Listing Reminders
* **Input**: `list reminders`
* **Output**:
  ```text
  delta> Active Reminders:
  1. check logs (due: tomorrow)
  ```

### Taking Notes
* **Input**: `take note DELTA should stay local first`
* **Output**:
  ```text
  delta> PENDING ACTION PLAN:
  1. productivity.take_note [local-write] - Save a local note.
     Arguments: content='DELTA should stay local first'

  Approve this exact action plan? [y/N] y
  delta> Note saved.
  ```

### Listing Notes
* **Input**: `list notes`
* **Output**:
  ```text
  delta> Saved Notes:
  - [2026-07-19 15:01:22] DELTA should stay local first
  ```
