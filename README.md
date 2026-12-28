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

## Donate & Support

| 🇻🇳 Lời nhắn từ Tác giả | 🇬🇧 Note from the Author |
| :--- | :--- |
| **Chúc Tết & Đối Đáp Họ Hàng 3D Pro** được kiến trúc và phát triển bởi **Duong Birken** trong hệ sinh thái **TikApp Live**. Chúc kênh TikTok LIVE của bạn luôn đông vui, rộn ràng lộc Xuân và bùng nổ tương tác 24/7! | **Lunar Family Banter 3D PRO** is engineered by **Duong Birken** as part of the **TikApp Live** interactive broadcast suite. Wishing your TikTok LIVE streams nonstop engagement and Lunar New Year prosperity! |

- 🌐 **Hệ sinh thái Game Tương Tác TikTok LIVE:** [**https://www.tik.ap.vn**](https://www.tik.ap.vn)
- 🌐 **Website Tác giả:** [**https://duongbirken.deta.vn**](https://duongbirken.deta.vn)
- 📱 **Zalo Hỗ trợ Kỹ thuật 1:1:** [**0931.159.428**](https://zalo.me/0931159428)


