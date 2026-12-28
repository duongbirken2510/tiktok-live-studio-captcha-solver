# TikTok Live Studio Captcha Solver

A lightweight Python utility designed to run in the background and assist with TikTok Live Studio verification prompts during streaming sessions.

> **Disclaimer:** This project is provided for educational and research purposes only. Please ensure your usage complies with TikTok's Terms of Service and applicable platform guidelines.

## Overview

- **Cross-platform support:** Compatible with Windows, macOS, and Linux.
- **Background operation:** Runs in a terminal window alongside TikTok Live Studio.
- **API-based processing:** Uses the SadCaptcha API for challenge resolution.
- **Configurable logging:** Supports runtime log levels (`LOG_LEVEL`) and optional image logging (`LOG_IMAGES=true`).

## Prerequisites

- Python `>= 3.10`
- `Tkinter` installed on your system
- `gnome-screenshot` (required on Linux)
- A valid API key from [SadCaptcha.com](https://www.sadcaptcha.com)
- **Single-monitor setup:** `pyautogui` currently only supports single-monitor environments.

## Installation

Install directly from PyPI:

```bash
pip install tiktok-live-studio-captcha-solver
```

Or install from source:

```bash
git clone https://github.com/duongbirken2510/tiktok-live-studio-captcha-solver.git
cd tiktok-live-studio-captcha-solver
pip install .
```

## Usage

Because this tool relies on `pyautogui` for screen capture and mouse input, OS-level permissions are required:

- **Windows:** Open `cmd` or `PowerShell` as **Administrator**, then run:
  ```bash
  python -m tiktok_live_studio_captcha_solver
  ```
- **macOS:** Grant **Accessibility** and **Screen Recording** permissions to your terminal app in **System Settings → Privacy & Security**, restart the terminal, and run:
  ```bash
  python -m tiktok_live_studio_captcha_solver
  ```
- **Linux (X11):** Ensure `gnome-screenshot` is installed (Wayland is not supported by `pyautogui`), then run:
  ```bash
  python -m tiktok_live_studio_captcha_solver
  ```

## Logging

You can customize runtime logging via environment variables:

```bash
LOG_LEVEL=INFO LOG_IMAGES=true python -m tiktok_live_studio_captcha_solver
```

## Credits

Originally created by [gbiz123](https://github.com/gbiz123/tiktok-live-studio-captcha-solver).

## Donate & Support

If you find this repository helpful and would like to support my work, you can buy me a coffee or donate via the links below. Every contribution is greatly appreciated!

- **Buy Me a Coffee:** [https://www.buymeacoffee.com/duongbirken](https://www.buymeacoffee.com/duongbirken)
- **GitHub Sponsors / PayPal:** *(Update with your preferred donation link)*
