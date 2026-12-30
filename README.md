<h1>
  <sub><img width="33" height="33" alt="NoFlame icon" src="https://github.com/user-attachments/assets/c42925dc-5852-4fc5-8f18-1ba5a60045b1" /></sub> NoFlame
</h1>

Stay muted, climb more.

- A lightweight, portable app that blocks Enter while you're in a League match.
- Helps you avoid impulsive messages and rage-quitting with random anti-tilt challenges when trying to close the app.
- No installation required. Available in English, Spanish, and Portuguese.

## What it does

- **Match-only protection:** Blocks `Enter` (and optionally `ESC`) only while a League match is open.
- **Anti-tilt close challenge:** Closing the app during a match triggers a random challenge:
  - **Wait:** 15 seconds, scaling up to 60s if you keep trying.
  - **Slot machine:** Hit `7 7 7` (odds drop the more you retry).
  - **Humbling phrase:** Type a short, medium, or long phrase in Spanish or English.
  - The challenge type and difficulty stay locked for the rest of the match.
- **Anti-tilt popup:** Blurs the app and shows random messages in English, Spanish, and Portuguese. Pressing **NO** restores everything as it was. Language can be changed mid-match; color stays locked.
- **Portable & lightweight:** No installation needed. Includes options to block ESC, start with Windows, open without a window, and hide the clock icon.

## How to run

1. Download `NoFlame-v1.2.zip` or `NoFlame.exe` from the [latest release](https://github.com/Goiox/NoFlame/releases/latest).
2. Extract and run `NoFlame.exe`. No install required.

<p align="center">
  <img width="500" height="110" alt="NoFlame-languages (3)" src="https://github.com/user-attachments/assets/bd0fd5a7-3b02-4f8d-9962-fe26aa999a9f" />
  <br><br>
  <img width="650" height="422" alt="NoFlame-preview" src="https://github.com/user-attachments/assets/617c8f33-7387-4f80-9f3f-e8f525f54074" />
  <br><br>
  <img width="650" height="422" alt="NoFlame challenge popup" src="https://github.com/user-attachments/assets/5b8dff66-ba58-4d7f-819f-d17546a9ff72" />
</p>

> **Requirements & Disclaimer**
> - **OS:** Windows 10/11 (64-bit). Portable app — no installer; delete the `.exe`/folder to remove it. If you enabled "Start with Windows", turn it off before deleting.
> - **Administrator permission:** Required so the low-level keyboard hook works reliably while the game client is focused.
> - **Windows / Antivirus warnings:** The app is not code-signed, so SmartScreen may warn you. Some antivirus engines may flag it as a false positive because of the keyboard hook. Source code is available in this repository.
> - **Privacy & local behavior:** Runs locally/offline, does not collect telemetry, and does not modify game files.
> - **Riot Games:** Not affiliated with, endorsed by, or verified by Riot Games. No third-party tool can guarantee account safety—use at your own risk.
