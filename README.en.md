<p align="right">
  <a href="./README.md">🇰🇷 한국어</a> | <b>🇺🇸 English</b> | <a href="./README.ja.md">🇯🇵 日本語</a>
</p>

# ChanSoo Kim — Engineering Portfolio

**A collection of end-to-end engineering projects spanning embedded & hardware-integrated real-time systems, zero-dependency Node.js/WebSocket backends, AI/RAG web apps, and C11 systems programming.**

---

## Featured Projects

| Project | Domain | Core Stack | Summary | Links |
| :--- | :--- | :--- | :--- | :---: |
| **Spot-AI Docent** (`docent_system`) | Embedded · AI · Realtime Web | `React 18`, `TypeScript`, `Node.js 24 WS/SSE`, `Strict RAG`, `STM32 Target` | Directional speaker-synced silent museum web app pushing 1:N zoomed SVG plates, multilingual large-text subtitles, and contextual Strict RAG Q&A | [Docs (EN)](https://github.com/chanchan9741-hash/docent_system/blob/main/README.en.md) |
| **Smart Audio Mixer** (`smart_mixer`) | Real-Time DSP · Firmware | `C++17`, `STM32H743 (155KB Zero-Heap)`, `WASAPI`, `PyTorch HTDemucs` | 5-channel real-time DSP mixer integrating Radix-2 FFT feedback suppression (AFS), ITU-R LUFS, 3-band EQ, STM32 firmware, and HTDemucs AI stem separation via USB VCP / HIL | [Docs (EN)](https://github.com/chanchan9741-hash/smart_mixer/blob/main/README.en.md) |
| **JLPT MASTER** (`JLPT`) | EdTech · PWA · Cloud Sync | `Vanilla JS (Zero-Build)`, `PWA`, `Firebase Firestore`, `Node.js` | JLPT N1–N5 PWA with 12,600+ questions, Anki SM-2 spaced repetition, automated mistake notebook, and 820KB-chunked Firestore & local Node.js sync | [Docs (EN)](https://github.com/chanchan9741-hash/JLPT/blob/main/README.en.md) · [Live](https://chanchan9741-hash.github.io/JLPT/) |
| **Chronicle AI TRPG** (`trpg`) | Full-Stack Web · LLM | `Express 5`, `Firebase Firestore`, `Google OAuth 2.0`, `OpenAI / Gemini` | Multi-session AI TRPG web engine syncing dynamic world state, inventory, bestiary, and illustrations in real time with Cloud Firestore | [Docs (EN)](https://github.com/chanchan9741-hash/trpg/blob/main/README.en.md) · [Live](https://trpg-3yyp.onrender.com/) |
| **TOS Mini Shell** (`Tos`) | Systems · OS Simulator | `C11`, `POSIX (fork/execvp/waitpid)`, `Make` | Two-layer C11 project integrating a POSIX user shell with a virtual PCB/queue/CPU scheduler simulator (`FCFS`, `Round-Robin`, `HRRN`) | [Docs (EN)](https://github.com/chanchan9741-hash/Tos/blob/main/README.en.md) |

---

## Core Tech Stack

![C++](https://img.shields.io/badge/C%2B%2B17-00599C?logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C11-A8B9CC?logo=c&logoColor=111)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React_18-61DAFB?logo=react&logoColor=111)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?logo=stmicroelectronics&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=111)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

---

## Key Problem-Solving Highlights (STAR Summary)

| Project | Situation | Task | Action | Result |
| :--- | :--- | :--- | :--- | :--- |
| **Spot-AI Docent**<br>(`docent_system`) | Multi-visitor audio overlap at exhibits and deictic follow-up context loss / hallucination risk | Decouple public speaker & 1:N silent visual sync, and ground Q&A in active segment context | Built zero-dep RFC 6455 WS sync, SVG auto-zoom + `Auto-Sync Lock`, and `lastSegmentIdx` contextual Strict RAG + CMS | Passed all 7 E2E smoke tests and verified zero-install 1:N live sync over LAN / mobile hotspot |
| **Smart Audio Mixer**<br>(`smart_mixer`) | Heap fragmentation risk on `1MB` SRAM MCU and inability to run PyTorch `HTDemucs` on MCU | Fit real-time DSP in zero-heap SRAM and partition AI stems via dual real/HIL link | Packed FFT AFS, LUFS, and STFT into `155.055 KB` static SRAM; linked PC WASAPI/HTDemucs via USB VCP & UDP HIL | Built 8 PC + 6 STM32 unit tests and two-window HIL real-time mixing verification |
| **JLPT MASTER**<br>(`JLPT`) | Study logs across 12,600+ items risk exceeding Firestore's `1 MiB` document cap | Ensure lossless cloud sync on static GitHub Pages PWA and automate mistake review | Implemented `820KB` threshold / `240k`-char overflow chunking, SM-2 enrollment, Nihonez bookmarklet, CSV/PDF export | Deployed live on GitHub Pages with safe cross-device sync for large study histories |
| **Chronicle AI TRPG**<br>(`trpg`) | Accumulated `Base64` artwork triggered `400 Payload Too Large`, plus mutable `Map` loss on saves | Control LLM context payload size and persist dynamic state across stateless Render restarts | Added prompt history image-skip filter, `Object.fromEntries` JSON packing, and multi-mode Firebase Admin init | Eliminated payload errors and deployed a stable live app on Render (`trpg-3yyp.onrender.com`) |
| **TOS Mini Shell**<br>(`Tos`) | Need an interactive CLI to compare OS scheduling policies and I/O blocking hands-on | Integrate a POSIX external-command shell with a virtual PCB/queue scheduler core | Separated `user/shell/` (`fork`/`execvp`/`waitpid`) from `core/` (`32` PCBs, `IntQueue`, `FCFS`/`RR`/`HRRN`) | Built a strict `-std=c11 -Wall -Wextra -pedantic` two-layer OS simulator |
