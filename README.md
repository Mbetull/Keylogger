# Keylogger

A small Python keylogger that records captured keystrokes and optionally sends notifications through Telegram. It saves logs to a timestamped file under `logs/`, and it can also send detected shortcut events to a Telegram bot.

> This repository is for educational use only. Use responsibly and only on devices you own or have permission to monitor.

## Features

- Capture keystrokes using `pynput`
- Detect desktop shortcuts such as:
  - `Ctrl+C`, `Ctrl+V`, `Ctrl+X`, `Ctrl+A`, `Ctrl+S`, `Ctrl+T`, `Ctrl+W`, `Ctrl+U`
  - `Ctrl+Shift+R`, `Ctrl+Shift+T`, `Ctrl+Shift+N`, `Ctrl+Shift+I`, `Ctrl+Shift+P`, `Ctrl+Shift+S`
  - `Alt+Tab`, `Alt+F4`, `Ctrl+Shift+Esc`, `Ctrl+Alt+Del`, `Win+R`, `Win+D`, `Win+E`, `Win+L`
- Log `Enter` and `Backspace` key events explicitly in the output
- Save captured keys to a log file in `logs/`
- Send shortcut notifications to a Telegram bot
- Prompt for destination selection on startup
- Supports command-line flags to skip prompt selection
- Uses `.env` for Telegram credentials, but can also ask at runtime
- Exit the program with `Pause`, `ScrollLock`, or `Ctrl+Alt+Shift+Q`

## Prerequisites

- Python 3.8+
- `pynput` package
- Optional: `python-dotenv` if you want `.env` support for Telegram credentials

## Setup

1. Clone the repository:

```bash
git clone https://github.com/Mbetull/Keylogger.git
cd Keylogger
```

2. Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies:

```powershell
pip install pynput
pip install python-dotenv
```

4. Copy `.env.example` to `.env` if you want to store a default Telegram token/chat ID locally:

```powershell
copy .env.example .env
```

Then edit `.env` to add your bot values.

## Configuration

The app reads Telegram credentials from environment variables first, so you can use `.env` if you have `python-dotenv` installed.

Place the following values in `.env`:

```text
TELEGRAM_BOT_TOKEN=your_bot_token_here
TELEGRAM_CHAT_ID=your_chat_id_here
```

If credentials are missing or invalid and Telegram logging is selected, the app asks for them at runtime.

## Running

From the project root:

```powershell
python .\app.py
```

If you run without flags, the app asks:

```text
Save captured keys to [t]elegram, [f]ile, or [b]oth?
```

Choose:
- `t` → send logs to Telegram only
- `f` → save logs to file only
- `b` → save logs to file and send to Telegram

## Command-Line Options

You can skip the prompt by using flags:

```powershell
python .\app.py --telegram
python .\app.py --file
python .\app.py --both
```

You can also pass Telegram credentials directly on the command line:

```powershell
python .\app.py --telegram --bot-token <token> --chat-id <chat_id>
```

## Log File Output

When file logging is enabled, logs are written to a timestamped file in `logs/`, such as:

```
logs/keylog_2026-05-17_170543.txt
```

The app writes a readable batch to the file every few seconds, including typed text and any special key labels. Modifier-only events such as `Ctrl`, `Alt`, and `Shift` are ignored in the file, while actual key presses are logged.

## Telegram Notifications

When Telegram logging is enabled, detected shortcut notifications are sent to the configured bot/chat ID.

Example notifications:

- `Copy detected: Ctrl + C`
- `Paste detected: Ctrl + V`
- `Refresh shortcut detected: Ctrl+Shift+R`
- `Win+L detected: lock screen`

## Exit Instructions

The program no longer stops on plain `Esc`.

Use one of these to exit safely:

- `Pause` (Break) key
- `ScrollLock` key
- `Ctrl+Alt+Shift+Q`

If these keys are not available or do not work in your environment, use `Ctrl+C` in the terminal or stop the Python process from Task Manager.

## Notes

- Do not commit your real `.env` file or bot token to GitHub.
- The `.gitignore` already excludes `.env`.
- This code is intended for learning and debugging, not for unauthorized monitoring.

## License

This repository does not include a formal license file. If you want, I can add a simple `LICENSE` section next.
