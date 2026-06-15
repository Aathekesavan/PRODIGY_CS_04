# Task 4: Simple Keylogger

This repository contains a simple Python-based keylogger developed as part of the Cybersecurity Internship at Prodigy InfoTech. The program records keyboard inputs, formats them for readability, and saves them locally to a file.

> [!CAUTION]
> **Ethical & Legal Notice**
> Keyloggers capture potentially sensitive user information. This software is designed for educational, research, and authorized testing purposes only. Do not use this tool on any system without the explicit permission of the owner.

---

## Features

- **Smart Formatting:** Normal characters are collected in a buffer, and pressing the `Backspace` key removes the last character in the buffer rather than outputting raw `[BACKSPACE]` markers. This creates a clean, readable text output.
- **Timestamp Logging:** Log sessions are separated with date and time headers, and a timestamp is printed each time the `Enter` key is pressed (starting a new line).
- **Special Key Identifiers:** Non-character keys (e.g. `[TAB]`, `[CTRL]`, `[ALT]`) are formatted within brackets to clearly distinguish them from ordinary text.
- **Graceful Termination:** The logger can be stopped at any time by pressing the `Esc` key on the keyboard or triggering a keyboard interrupt (`Ctrl+C`) in the terminal.

## Setup Instructions

1. Ensure **Python 3.x** is installed on your system.
2. Open a terminal/command prompt in this project directory.
3. Install the required dependency using the `requirements.txt` file:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Run the keylogger script:
   ```bash
   python keylogger.py
   ```
2. The keylogger will start and display a status message. Try opening another window (e.g., Notepad) and typing some text.
3. To stop logging, press the `Esc` key or press `Ctrl + C` in the running terminal.
4. Open the generated [keylog.txt](file:///d:/PRODIGY_CS_04/keylog.txt) file to view the recorded keystrokes.
