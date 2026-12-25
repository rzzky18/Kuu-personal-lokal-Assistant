<div align="center">

# ✦ Kuuuu

### Personal Desktop AI Assistant for Windows — Private, Hybrid, and Context-Aware

**Kuuuu** is a desktop AI assistant built for everyday Windows productivity. It combines local LLM inference (Ollama), Bring-Your-Own-Key (BYOK) cloud routing, OS-level automation, two-way voice interaction, a Telegram remote bridge, and a **Model Context Protocol (MCP)** client inside a lightweight dual-mode interface.

<br />

![Platform](https://img.shields.io/badge/Platform-Windows_11-0078D4?style=for-the-badge&logo=windows11&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![UI](https://img.shields.io/badge/UI-PySide6_(Qt_6)-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![AI Engine](https://img.shields.io/badge/AI-Ollama_%2B_Cloud_BYOK-111827?style=for-the-badge)
![Protocol](https://img.shields.io/badge/MCP-Client_Ready-6366F1?style=for-the-badge)
![License](https://img.shields.io/badge/Source-Private_Showcase-E11D48?style=for-the-badge)

<br />

[Overview](#-overview) •
[Dual-Mode UI](#-dual-mode-interface) •
[Architecture](#-system-architecture) •
[Key Features](#-key-features) •
[Security & Privacy](#-security--privacy) •
[Hardware Optimization](#-hardware-optimization) •
[Roadmap](#-roadmap)

</div>

---

> **🔒 Repository Notice**
>
> This repository serves strictly as **project documentation and showcase (Closed-Source)**. For security, privacy, and personal development reasons, **the source code is not publicly available**.

---

## 📸 Interface Preview

| Mode 1 — Clean Light Bento Dashboard | Mode 2 — Dark Frosted Spotlight (`Alt+Space`) |
| :---: | :---: |
| ![Dashboard Preview](docs/dashboard-preview.png) | ![Spotlight Preview](docs/spotlight-preview.png) |
| *Daily workspace: schedule, agent activity, memory & RAG, voice, and full chat.* | *Floating quick-command overlay with automatic active-context detection.* |

*(Replace the images in `docs/` with your own screenshots or demo GIFs before publishing.)*

---

## 🧭 Overview

Many desktop AI assistants either feel like wrapped web pages or consume too much memory alongside everyday work apps and games. **Kuuuu** is built around three practical goals:

1. **Privacy-First by Default** — Long-term memory, personal documents (RAG), and routine conversations run **locally** through Ollama. API keys and tokens are encrypted at the OS level.
2. **Action-Oriented Workflows** — Equipped with **22 built-in agent tools** and an **MCP client**, Kuuuu can inspect the screen, search local files, control Windows settings, run multi-step routines, and send files over Telegram — all protected by explicit human-in-the-loop approval.
3. **Engineered for Consumer Hardware** — Tuned to run smoothly on laptops with **8 GB RAM** and **6 GB VRAM** without stalling daily multitasking or gaming.

---

## 🖥️ Dual-Mode Interface

Kuuuu separates daily workspace management and quick commands into two coordinated modes:

| Aspect | Mode 1 — Bento Dashboard & Chat | Mode 2 — Spotlight Command Launcher |
| :--- | :--- | :--- |
| **Visual Style** | Clean light bento layout | Dark frosted glass overlay (Always-on-Top) |
| **Trigger** | Main window / System Tray / `Ctrl+D` | Global hotkey `Alt+Space` from any app |
| **Primary Use** | Daily summary, agent activity, Memory & RAG managers, full chat history, live HUD telemetry | Instant commands, zero copy-paste text selection, screen summary, 2×2 quick actions, inline streaming replies |
| **Sizing** | Native resizable window (DPI-safe) | Compact floating bar that expands when streaming responses |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    U["User (Desktop & Mobile)"] --> D["Mode 1: Bento Dashboard & Chat"]
    U --> S["Mode 2: Spotlight Launcher (Alt+Space)"]
    U --> T["Telegram Remote Bridge (Long Polling)"]

    S --> CS["Active Context Sensor (UIA + Safe Clipboard)"]
    CS --> G["Privacy, Terminal & Auto-DND Guard"]

    D --> R["Smart Hybrid LLM Router"]
    S --> R
    T --> R

    R -->|"Private / Local OS / Fallback"| OL["Local Ollama (Chat, Vision, Embeddings)"]
    R -->|"Heavy Tasks / Gaming Mode"| CL["Cloud BYOK (OpenAI-Compatible SSE)"]

    OL --> AE["Agent Execution Engine (Human-in-the-Loop)"]
    CL --> AE

    AE --> BT["22 Built-in Tools (OS, Files, Web, Vision, Reminders)"]
    AE --> MCP["MCP Client (Lazy Spawn + Idle Reaper)"]
    AE --> MEM["Local SQLite: Semantic Memory & RAG"]
```

---

## ✨ Key Features

### ⚡ 1. Zero Copy-Paste Contextual Spotlight
* Press `Alt+Space` anywhere — Kuuuu detects the foreground application and highlighted text **before** Spotlight takes focus.
* **Automatic Code vs. Prose Classification**:
  * Selecting **code or error tracebacks** switches the 2×2 grid to `Fix Bug`, `Explain Code`, `Refactor`, and `Unit Tests`.
  * Selecting **articles or messages** switches the grid to `Summarize`, `Translate`, `Draft Reply`, and `Polish Text`.
* **Safe Selection Capture**: prioritizes *Windows UI Automation* with a strict timeout, blocks `Ctrl+C` fallback inside terminals (including VS Code's integrated terminal), and never overwrites non-text clipboards (images/files).

### 🔀 2. Hybrid Mode: Smart Routing & BYOK
* Switch smoothly between **local Ollama** and **Cloud BYOK** providers (*Google Gemini, OpenAI, Groq, OpenRouter, DeepSeek, or custom OpenAI-Compatible endpoints*) via `Auto`, `Local`, or `Cloud`.
* **Resilient Auto-Fallback**: transient cloud failures (`429`, `500/502/503/504`, timeout, or offline connection) automatically fall back to local Ollama (unless *Gaming Mode* is active). Configuration/auth errors (`400/401/403/404`) surface verbatim for easy debugging.
* **Per-Message Engine Transparency**: every assistant bubble displays where it was processed:
  * `🟢 Local • <model>`
  * `🔒 Local • <model> (Privacy: Memory/RAG)`
  * `🟢 Local • <model> (Fallback: Cloud 503)`
  * `☁️ Cloud • <model>`
* **Gaming Mode (Evict VRAM)**: one click from the toolbar or System Tray unloads the local model from GPU VRAM immediately and pauses background watchers.

### 🔌 3. Model Context Protocol (MCP Client)
* Plug-and-play integration with external MCP servers over **`stdio`** (local, spawned without flashing console windows) and **`HTTP / SSE`** (remote).
* **Cached Semantic Tool Filtering**: filters combined built-in + MCP tools down to the most relevant subset (`≤ 12` for local LLMs, `≤ 24` for cloud) to maintain accuracy and speed even with many servers attached.
* **Per-Server Safety Policy**: supports *Auto-Approve Read-Only*, *Always Ask*, or *Trusted*, managed through a dedicated built-in UI dialog.

### 📱 4. Telegram Remote Bridge
* Control the laptop remotely without a VPS, cloud server, or port forwarding (uses HTTP Long Polling).
* **Remote Capabilities**: full agent chat, file search & transfer (50 MB Bot API limit with automatic `.zip` compression), `/layar` screenshot + CPU/RAM/battery summary, `/status`, `/reset`, `/batal`, and **Voice Notes (`.ogg`)** transcribed locally.
* **Remote Inline Keyboard Approval**: sensitive actions never hang behind a desktop popup — they send `[✅ Approve]` / `[❌ Reject]` buttons to Telegram with a 60-second expiry.
* **Away Mode (Non-Permanent Anti-Sleep)**: turns off the monitor while keeping the system awake via Win32 execution state so the bot stays reachable; automatically reverts when closed.

### 🧠 5. Long-Term Semantic Memory & Local RAG
* **Semantic Memory**: extracts useful facts/preferences with user approval and retrieves them via hybrid semantic + keyword search.
* **Local RAG**: indexes local documents (`.pdf`, `.txt`, `.md`, and code files) into searchable chunks for private, source-grounded answers.

### 🎙️ 6. Two-Way Voice Interface & Wake Word
* **Hybrid TTS**: neural voice synthesis (`Microsoft Edge Neural Voice`) with automatic offline fallback to Windows SAPI (`pyttsx3`).
* **Local STT & Hands-Free Wake Word**: offline transcription via `faster-whisper`, Push-to-Talk, wake word (**`"kuuuu"`**), and a reactive animated waveform orb.

### 🎭 7. Adaptive Persona & Proactive Background Watcher
* Configurable persona presets (*Balanced*, *Casual*, *Coding Partner*, *Concise*, *Custom*) plus optional **humor/roasting intensity levels** (Off through Level 3) with matching confirmation dialog copy.
* **Background Watcher**: checks for extended distractions, sustained extreme hardware load, late-night activity, overdue reminders, return from AFK, and optional in-memory *Vision Roast* (never writes screenshots to disk).
* Delivers comments through a non-focus-stealing floating toast with *Silent Night Mode* and a randomized 20–45 minute cooldown.

### 🛠️ 8. 22 Built-in Agent Tools & Multi-Step Routines
* **System & Files**: system info, directory listing, file search/read/write (aware of Windows Known Folder redirection including **OneDrive**), open windows list, clipboard reader, and PowerShell execution.
* **Media, Web & Vision**: volume/media/brightness control, screen lock, app/URL launcher, Spotify search, live web search, and screen vision analysis.
* **Productivity & Automation**: one-off/daily/weekly reminders, **Multi-Step Routines** (*Daily Briefing*, *Workspace Check*, *Focus Mode*), Telegram file delivery, and a live **HUD Telemetry Bar**.
* **Backup & Export**: local `.zip` backup/restore and chat export to Markdown (`.md`) or plain text (`.txt`).

---

## 🔐 Security & Privacy

| Guardrail Layer | Protection Provided |
| :--- | :--- |
| **Windows DPAPI Encryption** | Cloud API keys and Telegram bot tokens are encrypted per Windows user account and **excluded** from ZIP backups. |
| **Privacy Taint Guard** | Conversations touching Long-Term Memory or Local RAG automatically stay locked to the **local** model to prevent mid-session data leakage. |
| **Privacy Blacklist** | Disables automatic text capture and *Vision Roast* on password managers, Incognito/InPrivate windows, `.env` files, and banking pages. |
| **Terminal Blacklist** | Prevents simulated `Ctrl+C` (*SIGINT*) in `cmd`, `PowerShell`, `Windows Terminal`, and VS Code's integrated terminal. |
| **Auto-DND & Fullscreen Guard** | Suppresses background interruptions during meetings (Zoom, Meet, Teams), recording (OBS), or fullscreen games. |
| **Telegram Whitelist & Path Guard** | Strict numeric User ID validation on every update/callback plus blocked exfiltration of sensitive paths (`.ssh`, `.env`, browser cookies, local DB). |
| **Human-in-the-Loop Approval** | Mutating actions (file writes, shell commands, file transfers, destructive MCP tools) always require explicit confirmation. |

---

## ⚙️ Hardware Optimization

Tuned specifically for consumer laptops (**8 GB RAM / 6 GB VRAM**):

* **CPU-Only Embeddings & Short `keep_alive`**: runs `bge-m3` on CPU (`num_gpu: 0`) so it never evicts the main chat model from GPU VRAM, then unloads from RAM shortly after use.
* **MCP Lazy Spawn & Idle Reaper**: zero MCP subprocesses launched at startup. Servers spawn only on tool call and shut down automatically after being idle (default: 5 minutes).
* **Whisper STT Auto-Unload**: releases cached speech-to-text models from RAM after 10 minutes of inactivity.
* **Bounded Context & In-Memory Vision**: configurable `num_ctx` (`2048–8192`, default `4096`), in-memory JPEG screenshot compression, and reuse of the active multimodal model to avoid VRAM thrashing.
* **Strict UIA Timeout (`≤ 200 ms`)**: keeps `Alt+Space` instantaneous even inside Electron apps (Chrome / VS Code).
* **Realistic 8 GB Thresholds**: RAM alerts require `≥ 92%` sustained for 2 minutes, and cloud auto-fallback triggers at `≥ 96%` (keeping local OS queries on Ollama).

---

## 🧰 Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Language & Desktop UI** | Python 3.13, PySide6 (Qt 6) |
| **Local AI & Embeddings** | Ollama (`qwen3.5:4b` multimodal/tools, `bge-m3`) |
| **Cloud Integration** | OpenAI-Compatible SSE Streaming (Gemini, OpenAI, Groq, OpenRouter, DeepSeek) |
| **Extension Protocol** | Model Context Protocol (JSON-RPC 2.0 `stdio` & Streamable `HTTP/SSE`) |
| **Storage & Security** | Local SQLite, Windows DPAPI (`CryptProtectData`), Win32 API (`ctypes`, UI Automation) |
| **Audio & Vision** | `faster-whisper`, `PyAV`, Edge Neural TTS, `pyttsx3` (offline SAPI), Pillow |
| **Remote & Utilities** | Telegram Bot API (Long Polling), DuckDuckGo Search (`ddgs`), `psutil`, `pypdf` |

---

## 🗺️ Roadmap

- [x] Dual-Mode UI (Clean Light Bento Dashboard & Dark Frosted Spotlight)
- [x] Long-Term Semantic Memory & Local RAG
- [x] 22 Built-in Agent Tools, Screen Vision, Live Web Search & Multi-Step Routines
- [x] Two-Way Voice Interface (Hybrid TTS, Local Whisper STT & Wake Word `"kuuuu"`)
- [x] Zero Copy-Paste Contextual Spotlight with UIA Timeout & Terminal Blacklist
- [x] Adaptive Persona & Proactive Background Watcher
- [x] Hybrid BYOK Mode (Smart Routing, Privacy Taint Guard, Auto-Fallback & Gaming Mode)
- [x] Telegram Remote Bridge (Long Polling, `.ogg` Voice Notes, Inline Approval & Away Mode)
- [x] MCP Client (`stdio` + `HTTP/SSE`, Lazy Spawn, Idle Reaper & Semantic Tool Filter)
- [ ] Clipboard Vision & Instant OCR (`Win+Shift+S` → `Alt+Space`)
- [ ] Extended RAG (`.docx`, `.xlsx`, `.pptx`) & Watched Folder Auto-Sync
- [ ] Sentence-Streaming TTS & Barge-In support
- [ ] Smart Folder Janitor with plan preview & 1-Click Undo
- [ ] Scheduled Autopilot & silent Windows auto-start

---

## 📄 Status & License

**All Rights Reserved — Private / Closed-Source Project.**

All source code, internal configurations, and local assets for **Kuuuu** are kept private and are not publicly distributed. No permission is granted to copy, modify, or redistribute this project without explicit consent from the owner.

---

<div align="center">

Focused on **local privacy**, **hardware efficiency**, and **practical desktop automation**.

*Interested in discussing architecture, ideas, or collaboration?*
**Contact:** [GitHub](https://github.com/rzzky18) • [Email](mailto:m.rizkypurnama56@gmail.com)

</div>
