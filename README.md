# Educational Keyboard Event Logger

> **For authorized educational use only.** This project demonstrates keyboard-event handling, GUI controls, JSON serialization, and file I/O in Python. Run it only on a computer you own or where every affected user has given clear, informed consent. Do not use it to collect passwords, personal messages, financial details, or any other sensitive information.

## Overview

This small desktop application uses Tkinter for its graphical interface and `pynput` to observe keyboard events. After the user explicitly clicks **Start Keylogger**, it records key press and key release events during the current session, then writes the data to local text and JSON files.

It is intended as a learning exercise for:

- Tkinter window and button creation
- Python threading
- Event listeners and callbacks
- Writing structured data with `json`
- Timestamping activity with `datetime`
- Understanding the privacy and security implications of input monitoring

## Features

- A simple Tkinter desktop window
- Explicit user-started listener
- Captures both `press` and `release` events
- ISO 8601 timestamps for every event
- Human-readable event output in `logs.txt`
- Structured event history in `logs.json`
- Background listener startup so the GUI remains responsive

## Requirements

- Python 3.9 or later
- A desktop environment supported by Tkinter and `pynput`

Install the external dependency:

```bash
python -m pip install pynput
```

Tkinter is included with most standard Python installations. On Linux, you may need to install the system package that supplies Tk support for your Python distribution.

## Setup

1. Save the supplied Python program as `keylogger.py` in a new project folder.
2. (Recommended) Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   macOS/Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install the dependency:

   ```bash
   python -m pip install pynput
   ```

4. Run the program:

   ```bash
   python keylogger.py
   ```

## Usage

1. Launch the program. A window titled **Keylogger Project** appears.
2. Click **Start Keylogger** to start the listener.
3. Type a short, non-sensitive test phrase in an application you control.
4. Inspect the locally created log files in the same folder as the script.
5. Close the application when the exercise is complete.

The current implementation starts only one listener per program run. Clicking the button again while it is active has no effect.

## Output files

| File | Contents | Write behavior |
| --- | --- | --- |
| `logs.txt` | A space-separated list of released keys | Appended to on every release event |
| `logs.json` | An array of press/release event objects | Rewritten after each captured event |

An event in `logs.json` has this shape:

```json
{
  "event": "press",
  "key": "'a'",
  "time": "2026-12-03T10:30:15.123456"
}
```

## How it works

The application creates a Tkinter `Tk` window and exposes a button. Clicking that button launches `start_keylogger()` on a background thread. That function builds a `pynput.keyboard.Listener` using two callback functions:

- `on_press(key)` records a `press` event, adds it to the in-memory `key_list`, and rewrites `logs.json`.
- `on_release(key)` records a `release` event, updates the JSON file, and appends the released key to `logs.txt`.

The listener maintains an in-memory list for the current run. The JSON file is written with an indentation level of two spaces so it is easy to inspect during the exercise.

## Privacy, safety, and responsible use

Keyboard events can contain highly sensitive information. Before running this project:

- Obtain explicit permission from everyone whose input could be recorded.
- Use a dedicated test account or offline test application; never enter real credentials while the listener is active.
- Keep generated logs private and delete them when the lesson is finished.
- Do not run the program in the background, package it for covert execution, add persistence, or transmit logs anywhere.
- Follow your school's, workplace's, operating system's, and local legal requirements.

This repository deliberately does not include hidden execution, automatic startup, remote upload, credential filtering, or other features that would make collection covert or intrusive.

## Known limitations

- The listener has no in-app stop button; ending the program stops it.
- Log files may grow during extended testing.
- File writes happen for every event, which is simple for demonstrations but not optimized for performance.
- Some operating systems may require accessibility/input-monitoring permissions before `pynput` can observe global keyboard events.
- The `key_strokes` variable stores released keys in memory but is not displayed in the interface.

## Suggested educational improvements

Safe enhancements for a classroom version include:

- Add a visible **Stop** button and listener status label.
- Record events only while the app's own test text field has focus.
- Add a **Clear test logs** button with a confirmation dialog.
- Store logs in a user-selected folder.
- Show a clear consent notice before recording begins.
- Add unit tests for the JSON record format and file-writing helpers.

## Project structure

```text
educational-keyboard-event-logger/
├── keylogger.py       # Tkinter application and event callbacks
├── requirements.txt   # Contains pynput
├── .gitignore         # Excludes local runtime logs and virtual environments
└── README.md          # Project documentation
```

Suggested `requirements.txt`:

```text
pynput
```

Suggested `.gitignore` entries:

```gitignore
.venv/
__pycache__/
*.py[cod]
logs.txt
logs.json
```

## License

Choose a license appropriate for your repository, such as the MIT License for a portfolio or educational project. If you do not add a license file, others generally do not receive permission to reuse your code.

