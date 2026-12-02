<p align="right">
  <a href="./README.md">🇰🇷 한국어</a> | <a href="./README.en.md">🇺🇸 English</a> | <b>🇯🇵 日本語</b>
</p>

# キム・チャンス (ChanSoo Kim) — エンジニアリング・ポートフォリオ

**組込み・ハードウェア連携のリアルタイムシステムから、ゼロ依存 Node.js / WebSocket バックエンド、AI/RAG Webアプリ、C11システムプログラミングまで一貫して設計・実装したプロジェクト集です。**

---

## Featured Projects

| プロジェクト | 分野 | 主な技術スタック | 概要 | リンク |
| :--- | :--- | :--- | :--- | :---: |
| **Spot-AI Docent** (`docent_system`) | Embedded · AI · Realtime Web | `React 18`, `TypeScript`, `Node.js 24 WS/SSE`, `Strict RAG`, `STM32 Target` | 展示室の超指向性スピーカー再生区間に合わせ、無音Webアプリへ拡大図版・多言語/大文字字幕・文脈連動Strict RAGのQ&Aを1:N同期するスマートミュージアムシステム | [日本語版 (JA)](https://github.com/chanchan9741-hash/docent_system/blob/main/README.ja.md) |
| **Smart Audio Mixer** (`smart_mixer`) | Real-Time DSP · Firmware | `C++17`, `STM32H743 (155KB Zero-Heap)`, `WASAPI`, `PyTorch HTDemucs` | Radix-2 FFTハウリング抑制(AFS)・ITU-R LUFS・3-Band EQをSTM32組込みFW（Zero-Heap）とPC WASAPI/HTDemucs HIL連携で実現した5chミキサー | [日本語版 (JA)](https://github.com/chanchan9741-hash/smart_mixer/blob/main/README.ja.md) |
| **JLPT MASTER** (`JLPT`) | EdTech · PWA · Cloud Sync | `Vanilla JS (Zero-Build)`, `PWA`, `Firebase Firestore`, `Node.js` | N1〜N5過去問12,600+問、Anki SM-2忘却曲線復習、自動誤答ノート、820KBチャンク分割によるFirestore＆ローカル同期対応PWA | [日本語版 (JA)](https://github.com/chanchan9741-hash/JLPT/blob/main/README.ja.md) · [Live](https://chanchan9741-hash.github.io/JLPT/) |
| **Chronicle AI TRPG** (`trpg`) | Full-Stack Web · LLM | `Express 5`, `Firebase Firestore`, `Google OAuth 2.0`, `OpenAI / Gemini` | 会話文脈・所持品・モンスター図鑑をCloud Firestoreとリアルタイム同期し、AIゲームマスターが物語・戦闘・挿絵を生成するWeb TRPGエンジン | [日本語版 (JA)](https://github.com/chanchan9741-hash/trpg/blob/main/README.ja.md) · [Live](https://trpg-3yyp.onrender.com/) |
| **TOS Mini Shell** (`Tos`) | Systems · OS Simulator | `C11`, `POSIX (fork/execvp/waitpid)`, `Make` | POSIX外部コマンド実行シェルとPCB・Ready/Waitingキュー・CPUスケジューラ（`FCFS`/`RR`/`HRRN`）を統合したC11製OSシミュレータ | [日本語版 (JA)](https://github.com/chanchan9741-hash/Tos/blob/main/README.ja.md) |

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

## 問題解決ハイライト（STAR サマリー）

| プロジェクト | Situation (状況) | Task (課題) | Action (行動) | Result (結果) |
| :--- | :--- | :--- | :--- | :--- |
| **Spot-AI Docent**<br>(`docent_system`) | 複数観覧者の音声競合リスク、および指示語を含む追質問での文脈欠落・誤答リスク | 共用スピーカーと1:N無音アプリ同期を分離し、区間文脈連動のStrict RAGを構築 | ゼロ依存RFC 6455 WS同期、SVG自動ズーム＋`Auto-Sync Lock`、`lastSegmentIdx`結合RAG＆CMSを実装 | 統合スモークテスト全7項目に合格し、インストール不要のLAN/テザリング1:Nリアルタイム同期を検証 |
| **Smart Audio Mixer**<br>(`smart_mixer`) | `1MB` SRAMマイコンでのヒープ断片化リスクとPyTorch `HTDemucs` のMCU実行不可制約 | Zero-Heap構成でのオンボードDSP収容とPC側AIステムとの実機/HIL双方向連携 | `155.055 KB` 静的SRAMにFFT AFS・LUFS・STFTを実装し、USB VCP＆UDP HILでPC WASAPI/HTDemucsを統合 | PC側8モジュール＋STM32側6項目の単体テストおよび2ウィンドウHILリアルタイムミキシング検証環境を構築 |
| **JLPT MASTER**<br>(`JLPT`) | 12,600+問の学習履歴蓄積に伴うCloud Firestore `1 MiB` 上限超過リスク | 静的PWA（GitHub Pages）構成で大容量クラウド同期と誤答復習の自動化を両立 | `820KB` 閾値/`240k`文字自動分割同期、SM-2自動登録、Nihonez取込、CSV/PDF出力を実装 | GitHub Pages上で公開運用し、大容量履歴でも欠損しないマルチデバイス同期基盤を確立 |
| **Chronicle AI TRPG**<br>(`trpg`) | `Base64` 挿絵蓄積による `400 Payload Too Large` および可変 `Map` 保存欠損・重複起動 | LLMコンテキスト容量制御とステートレス環境での状態永続化 | プロンプト履歴の画像スキップフィルタ、`Object.fromEntries` 変換、4通りFirebase Admin初期化を実装 | トークン超過障害を解消し、Renderライブサービス（`trpg-3yyp.onrender.com`）として安定稼働 |
| **TOS Mini Shell**<br>(`Tos`) | OSプロセス状態遷移とスケジューリング方針の挙動をCLIで実験・比較する環境が必要 | POSIX外部コマンドシェルとI/O待機含む仮想カーネルスケジューラを統合 | `user/shell/`（`fork`/`execvp`/`waitpid`）と `core/`（32 PCB, `IntQueue`, `FCFS`/`RR`/`HRRN`）を分離実装 | `-std=c11 -Wall -Wextra -pedantic` 準拠の2層OSシミュレータを構築しティック単位比較を実現 |
