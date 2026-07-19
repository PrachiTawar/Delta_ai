# DELTA Manual Testing Checklist

Use this checklist to verify DELTA's operations after completing installations or package updates.

## 1. Core Chat Loop & Fallback Mode
Verify basic command loop start and exit logic.

- [ ] **Launch DELTA**:
  ```powershell
  python -m delta_ai
  ```
  Expected output: `DELTA is online. Type 'exit' to stop.`
- [ ] **Enter basic chat greeting** (without Ollama running):
  ```text
  hello
  ```
  Expected output: Fallback message stating: `"I am running without a local model right now. I can still handle local actions..."`
- [ ] **Exit loop**:
  ```text
  exit
  ```
  Expected output: `DELTA shutting down.`

---

## 2. Local Memory & Preference Profiling
Verify that natural language preference extractions match and recall properly.

- [ ] **Relaunch and set preference**:
  ```text
  remember my editor is VS Code
  ```
  Expected output: `delta> I stored that in local memory.`
- [ ] **Recall specific topic**:
  ```text
  what do you remember about editor
  ```
  Expected output: A list showing `- favorite editor is VS Code` or similar.
- [ ] **Add secondary setting**:
  ```text
  my favorite terminal is Windows Terminal
  ```
  Expected output: `delta> I stored that in local memory.`
- [ ] **Recall second preference**:
  ```text
  what do you remember about terminal
  ```
  Expected output: A list containing `Windows Terminal`.

---

## 3. Safe OS Action Confirmation
Verify that safety prompts correctly intercept commands affecting the system and show arguments.

- [ ] **Request folder creation**:
  ```text
  create folder test_sandbox
  ```
  Expected output:
  ```text
  delta> PENDING ACTION PLAN:
  1. files.create_folder [local-write] - Create a folder.
     Arguments: path='test_sandbox'
  Approve this exact action plan? [y/N]
  ```
- [ ] **Reject the action**:
  Type `N` or press Enter.
  Expected output: `delta> Action cancelled.` Verify in file explorer that `test_sandbox` was NOT created.
- [ ] **Approve the action**:
  Request folder creation again and type `y`.
  Expected output: `delta> Done.` Verify that the `test_sandbox` folder was created in your current directory.

---

## 4. Screen Understanding (OCR & Vision)
Verify screenshot capture, OCR text extraction, and vision summaries.

- [ ] **Capture Screenshot**:
  ```text
  take screenshot
  ```
  Approve the plan. Expected output: A message indicating the screenshot was saved under `data/screenshots/`.
- [ ] **Read Screen text**:
  ```text
  read my screen
  ```
  Approve the plan. If Tesseract is installed, expected output is text captured from your current active window. If not installed, it should display a graceful setup prompt.
- [ ] **Understand Screen**:
  ```text
  what is on my screen
  ```
  Approve the plan. If Ollama vision model LLaVA is running, it will display a natural language summary of the screen.

---

## 5. Voice Loop
Verify speech interfaces and voice processing pipeline.

- [ ] **Start Voice Text-only loop**:
  ```powershell
  python -m delta_ai --voice-text
  ```
  Verify you can input commands and receive speech console logs:
  `you voice> ...`
- [ ] **Start Voice push-to-talk loop**:
  ```powershell
  python -m delta_ai --voice --voice-seconds 5
  ```
  Speak a command (e.g. "remember my shell is PowerShell") during the 5-second window. Verify it transcribes, executes, and speaks back the response.

---

## 6. Coding Automation Tools
Verify project structure parsing, Git utilities, and test commands.

- [ ] **Inspect Project**:
  ```text
  inspect project in .
  ```
  Expected output: Displays folders, files, and project markers like `pyproject.toml` or `requirements.txt`.
- [ ] **Git Status**:
  ```text
  git status in .
  ```
  Expected output: Outputs status lines from Git.
- [ ] **Run Tests**:
  ```text
  run tests in .
  ```
  Expected output: Triggers the test command for Python projects (`pytest` or `run_tests.py`) after shell safety confirmation.

---

## 7. Productivity Integrations
Verify note taking and reminders.

- [ ] **Create Note**:
  ```text
  take note DELTA should stay local first
  ```
  Expected output: Prompts for confirmation and saves note.
- [ ] **List Notes**:
  ```text
  list notes
  ```
  Expected output: Displays notes saved including the entry above.
- [ ] **Create Reminder**:
  ```text
  remind me to check logs tomorrow
  ```
  Expected output: Prompts for confirmation and saves reminder.
- [ ] **List Reminders**:
  ```text
  list reminders
  ```
  Expected output: Displays active reminders.
