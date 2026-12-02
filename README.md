# 김찬수 (ChanSoo Kim) — Engineering Portfolio

**임베디드/하드웨어 연동 실시간 시스템**, **Zero-Dep 백엔드 & AI 서비스**, **C11 시스템 프로그래밍**까지 직접 설계하고 구현한 프로젝트 모음입니다.

---

## Featured Projects

| 프로젝트 | 분야 | 핵심 기술 | 요약 | 링크 |
| :--- | :--- | :--- | :--- | :---: |
| **Spot-AI Docent** (`docent_system`) | Embedded · AI · Realtime Web | `React 18`, `TypeScript`, `Node.js 24 WS/SSE`, `Strict RAG`, `STM32 Target` | 현장 초지향성 스피커 재생 구간에 맞춰 무음 앱으로 확대 시각자료·다국어 자막·문맥 연동 AI Q&A를 1:N 동기화하는 스마트 박물관 시스템 | [Repo](https://github.com/chanchan9741-hash/docent_system) |
| **Smart Audio Mixer** (`smart_mixer`) | Real-Time DSP · Firmware | `C++17`, `STM32H743 (155KB Zero-Heap)`, `WASAPI`, `PyTorch HTDemucs` | Radix-2 FFT 하울링 억제(AFS)·ITU-R LUFS·3-Band EQ를 STM32 온보드 펌웨어와 PC WASAPI/HTDemucs HIL로 구현한 5채널 믹서 | [Repo](https://github.com/chanchan9741-hash/smart_mixer) |
| **JLPT MASTER** (`JLPT`) | EdTech · PWA · Sync | `Vanilla JS (Zero-Build)`, `PWA`, `Firebase Firestore`, `Node.js` | N1~N5 기출 12,600+문항, Anki SM-2 복습, 자동 오답노트 및 820KB 청킹 기반 Firestore·로컬 동기화를 지원하는 JLPT 학습기 | [Repo](https://github.com/chanchan9741-hash/JLPT) · [Live](https://chanchan9741-hash.github.io/JLPT/) |
| **Chronicle AI TRPG** (`trpg`) | Full-Stack Web · LLM | `Express 5`, `Firebase Firestore`, `Google OAuth 2.0`, `OpenAI / Gemini` | 대화 문맥·인벤토리·몬스터 도감을 Firestore와 동기화하며 AI 마스터 서술·전투·삽화를 실시간 진행하는 웹 TRPG 엔진 | [Repo](https://github.com/chanchan9741-hash/trpg) · [Live](https://trpg-3yyp.onrender.com/) |
| **TOS Mini Shell** (`Tos`) | Systems · OS Simulator | `C11`, `POSIX (fork/execvp/waitpid)`, `Make` | POSIX 외부 명령 실행 쉘과 PCB·Ready/Waiting Queue·CPU 스케줄러(`FCFS`/`RR`/`HRRN`)를 통합한 OS 시뮬레이터 | [Repo](https://github.com/chanchan9741-hash/Tos) |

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

## Engineering Highlights

- **실시간 하드웨어/소프트웨어 통합 설계:** `Smart Audio Mixer`에서 STM32H743용 Zero-Heap 정적 SRAM DSP(`155KB`)와 Win32/WASAPI HIL 시뮬레이터를 분리·연동했고, `Spot-AI Docent`에서 Edge 스피커 구간 제어와 1:N WebSocket 무음 동기화 아키텍처를 설계·구현했습니다.
- **Zero-Dependency 런타임 지향:** `Spot-AI Docent` 백엔드(RFC 6455 WebSocket + SSE + HTTP)와 `JLPT` 로컬 동기화 서버를 외부 npm 패키지 없이 Node.js 표준 라이브러리만으로 구현해 배포·실행 마찰을 제거했습니다.
- **실전 장애 및 제약 해결 경험:** `Chronicle AI TRPG`의 Base64 히스토리 Payload 초과 및 `Map` 직렬화 유실 문제 해결, `JLPT`의 Cloud Firestore 1MiB 문서 한도 우회를 위한 820KB 자동 청킹 알고리즘 구현 등 서비스 운영 중 발생하는 문제를 구조적으로 해결했습니다.
