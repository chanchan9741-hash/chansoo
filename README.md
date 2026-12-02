<p align="right">
  <b>🇰🇷 한국어</b> | <a href="./README.en.md">🇺🇸 English</a> | <a href="./README.ja.md">🇯🇵 日本語</a>
</p>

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

## Key Problem-Solving Highlights (STAR Summary)

| 프로젝트 | Situation (상황 · 문제) | Task (과제) | Action (행동) | Result (결과) |
| :--- | :--- | :--- | :--- | :--- |
| **Spot-AI Docent**<br>(`docent_system`) | 다중 관람객 동시 접근 시 스피커 언어 충돌 및 지시어 꼬리 질문 문맥 유실·환각 위험 | 공용 스피커 + 1:N 무음 웹앱 싱크 및 문맥 연동 Strict RAG 구축 | Node.js Zero-Dep RFC 6455 WS, SVG 자동 줌 + `Auto-Sync Lock`, `lastSegmentIdx` 결합 RAG & CMS 구현 | 스모크 테스트 7항목 전량 통과, `npm install` 없는 LAN/핫스팟 실시간 1:N 연동 검증 |
| **Smart Audio Mixer**<br>(`smart_mixer`) | MCU(`1MB` SRAM) 힙 단편화 위험 및 MCU 실행 불가 AI 스템(`HTDemucs`) 통합 필요 | Zero-Heap 온보드 DSP 경량화 & PC AI 스템·HIL 양방향 연동 | STM32 `155.055 KB` 정적 SRAM DSP(Radix-2 FFT AFS·LUFS·STFT) + PC WASAPI/HTDemucs USB VCP·UDP HIL 구현 | PC 8종 + STM32 6종 단위 테스트 슈트 및 2창 HIL 실시간 믹싱 검증 구조 완성 |
| **JLPT MASTER**<br>(`JLPT`) | `12,600+`문항 이력 누적 시 Cloud Firestore `1 MiB` 문서 한도 초과 및 복습 단절 위험 | 무서버(GitHub Pages PWA) 환경 대용량 동기화 & 오답-복습 자동화 | `820KB` 초과 시 `240,000자` 자동 청킹(`firebase-sync.js`) + SM-2 자동 편입 + Nihonez 북마클릿·CSV/PDF 출력 | GitHub Pages 정적 PWA 실배포 및 대용량 학습 기록 멀티 디바이스 무손실 동기화 확립 |
| **Chronicle AI TRPG**<br>(`trpg`) | `Base64` 삽화 누적에 따른 `400 Payload Too Large` 및 가변 `Map` 직렬화 누락·새로고침 중복 | LLM 컨텍스트 용량 제어 및 무상태 클라우드 영속화 | 히스토리 내 이미지 문자열 인터셉터 필터, `Object.fromEntries` 패킹, Firebase Admin 다중 초기화 구현 | 토큰 초과 장애 차단 및 Render 실서비스(`trpg-3yyp.onrender.com`) 안정 배포 |
| **TOS Mini Shell**<br>(`Tos`) | OS 프로세스 생명주기와 스케줄링 정책별 차이를 CLI에서 직접 실험·관찰할 도구 필요 | POSIX 쉘 + I/O 포함 가상 커널 스케줄러 2계층 통합 | `user/shell/`(`fork`/`execvp`/`waitpid`) + `core/`(최대 32 PCB, `IntQueue`, `FCFS`/`RR`/`HRRN`) 모듈 구현 | `-std=c11 -Wall -Wextra -pedantic` 기반 2계층 시뮬레이터 구축 및 정책별 틱 비교 가능 |
