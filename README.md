# Yonghun Jeon

Android, Windows, and systems developer. I build production tools at [Safe System](https://play.google.com/store/apps/details?id=com.yong.safe_team) and personal apps, and I use **Grok** every day — from Grok Bot workflows to Grok Build sessions I drive from my phone.

전용훈. 사내 툴과 개인 앱을 만들고, Grok Bot·Grok Build와 함께 개발합니다. 이 페이지는 [Grok for Builders](https://grok.com/builders) 검토용 소개입니다. 플래그십 소스는 비공개이며, 요청하시면 저장소 접근을 열어 드립니다.

I've been a paying Cursor user since September 2024. I started with the Cursor editor, and I still build and run these projects every day — now with Grok Build and Grok Bot.

Intended public repo: [`yonghunJeon/portfolio`](https://github.com/yonghunJeon).

---

## How I build with Grok

- **Grok Bot workflows.** Besides this assistant, I run dedicated Grok Bots for publishing to my Tistory blog [가짜개발자](https://iwbap.tistory.com), uploading to Threads, and managing Threads follow-backs. The main bot helps plan and review; coding stays on my local PCs.
- **Grok Build in the IDE.** I use Grok Build (and Codex) on those machines, and **Worker Manager** so I can watch and continue the same sessions from Android.

---

## Worker Manager — headline Grok project

A personal control plane for AI coding sessions. From my phone I can list, read, start, and continue conversations that are actually running on my PCs, then send prompts, attachments, model choices, and answers to tool or permission questions.

**Why hooks, and why it matters for Grok.** Today the integration is **Grok Build only** — not the Grok API. Worker Manager talks to the Grok Build / Cursor session through an IDE extension. In that official extension-style path, the Grok Build chat panel and the Grok Build CLI do not share one conversation, so context does not carry across. To close that gap I install managed [Cursor hooks](https://cursor.com/docs/hooks) (`hooks.json`). A Go helper records hook events (prompt submit, assistant response, stop, and related session state) so the same Grok Build run can be monitored and driven from the Android app, alongside Codex and Claude Code sessions. Disconnecting Cursor removes only Worker Manager’s hook entries and leaves any hooks I added myself.

**Architecture**

```text
Android app  (Kotlin / Jetpack Compose, com.yong.worker_manager)
     │
     ▼
Self-hosted server  (Go, SQLite, admin web UI)
     │
     ├── IDE extension  (TypeScript + Go helper, VSIX)
     │      Cursor / Grok Build via hooks + local session reads
     │      Codex and Claude Code relays
     └── Phone-control MCP  (Python), optional, on the PC
```

Worky, a built-in assistant in the app, can answer using the selected PC and shared server memory. Other capabilities include usage and quota handling, forwarding a finished answer to another chat (including across PCs), and pairing by password or QR.

**Status.** Private, in active use. Android source was 2.5.55 as of early December 2026. Not listed on Google Play.

**If I had Grok Ultra / API access** I would add a direct Grok API path so sessions do not have to depend on the hook workaround. That is a plan, not something I have shipped.

**Question for the Grok team.** I've used Cursor since September 2024 and now do this work daily in Grok Build and Grok Bot. Is sharing a single session between the Grok Build IDE-extension chat panel and the Grok Build CLI not supported yet, or is a unified session on the roadmap? I currently use the hook-based workaround above so I can follow and drive the same conversation from my phone, and I would gladly switch to an official integration if one exists or is planned.

Source is private; access available on request. Screenshots for this project are available on request.

---

## Company work — (주)세이프시스템 (Safe System)

In-house products I work on at Safe System Co., Ltd. Descriptions stay at a public, high level. The Android SAFE TEAM listing is published under **(주)세이프시스템**.

### SAFE TEAM

Remote support so a company representative can see a shared PC list and control authorized Windows and Mac computers from a desktop admin program or from Android — screen, clipboard, and files, with adaptive video quality and WebRTC.

- **Windows / macOS / server:** private repo `safe_remote` (C# agent, host, admin, and viewer; native WebRTC; Node.js TEAM server and admin web; macOS agent and admin).
- **Android:** private repo `safeteam_android` (Kotlin / Compose, WebRTC). Package `com.yong.safe_team`. [Google Play](https://play.google.com/store/apps/details?id=com.yong.safe_team) (updated 4 Dec 2026; Play listing 1.11.8, source follow-up 1.11.9).

**Windows admin program** (v1.9.12 as of Dec 2026): the PC list with online status and groups, program and agent update management, and account permissions. PC names, API keys, and account IDs are blurred in these screenshots.

![SAFE TEAM Windows admin: registered PC list](screenshots/safe-team-admin-pc-list.png)

![SAFE TEAM Windows admin: program updates](screenshots/safe-team-admin-program-updates.png)

![SAFE TEAM Windows admin: accounts, with a per-account AI diagnostics permission](screenshots/safe-team-admin-accounts-ai-permission.png)

**Android app:**

![SAFE TEAM Android login](screenshots/safe-team-login.png)

**Read-only AI diagnostics.** An authorized admin can let an AI coding tool inspect a PC they are already remote-connected to: screen capture, event and SAFE TEAM logs, files, and read-only SQLite queries. It connects through a local MCP bridge to **Claude Code, Codex, and Cursor** (with Cursor, the model you pick, including **Grok**, uses the same bridge), so it supports Grok among several AI providers. It is opt-in per account, never passes API keys or session cookies to the AI, masks known secret formats, blocks credential stores, and writes an audit record.

### Other in-house tools

| Product | Repos (all private unless noted) | What it is |
| --- | --- | --- |
| SAFE PASS | `safepass`, `safepass_android` | Account / sign-in used by TEAM and related apps (web + Android auth SDK) |
| SAFE CLOUD | `safecloud`, `safecloud_android` | Cloud companion (Python server, Kotlin Android client) |
| SafeCompare | `SafeCompare`, `SafeCompare_android` | Comparison tool (Python, Kotlin) |
| SafeReizePic | `SafeReizePic`, `SafeReizePic_android` | Image-resize tool (Python, Kotlin) |
| SafeEditor | `SafeEditor` | Editor utility (Python) |
| SafeRun | `SafeRun` | Run / launch utility (Python) |
| SAFE LINK VIEW | `SAFELINK-VIEW` | Link viewer (JavaScript) |
| Safe Certificate | `safecertificate` | Certificate utility (Python) |
| Company homepage | `safesystem_homepage` | Public site (TypeScript) |
| DIP switch calculator | `dip_calculator` | Address calculator for fire detectors/relays, branded Safe System; listed on Play under JeonYongHun: [`com.SFT.dip_calculator`](https://play.google.com/store/apps/details?id=com.SFT.dip_calculator) |
| Program Checker | [`program_checker`](https://github.com/yonghunJeon/program_checker) (public) | Windows process monitor that can restart an unresponsive program (Python) |

`SAFE_TEST` is an internal test project (Python).

![DIP Calculator](screenshots/dip-calculator-decimal.png)

![DIP Calculator, reversed switch orientation](screenshots/dip-calculator-reversed.png)

---

## Personal projects

### 낱말등불 (korean-daily-word)

A Korean (and English) daily word game for Android. Kotlin / Compose, Room, DataStore. Application id `com.yonghunjeon.koreandailyword`, source version 0.1.0. Private, in development; not on Google Play as of December 2026.

### 블루톡 (BlooTalk)

Decentralized Bluetooth-mesh / offline chat, with optional geohash channels and end-to-end encryption for private messages. Kotlin. [Google Play](https://play.google.com/store/apps/details?id=com.bluetalk.android) (`com.bluetalk.android`). Private repo `blootalk`.

![BlooTalk overview](screenshots/bluetalk-overview.png)

![BlooTalk Bluetooth roles](screenshots/bluetalk-bluetooth.png)

### MCTS

Coin trading practice and related tools (charts, order types, automation settings). Kotlin. [Google Play](https://play.google.com/store/apps/details?id=com.yong.mcts) (`com.yong.mcts`). Private repo `mcts`.

![MCTS chart](screenshots/mcts-chart.png)

![MCTS order types](screenshots/mcts-order.png)

### Other personal work

Private unless a link is given.

- **PromptCanvas**, **Jamsi**, **reset-radar** — Java Android experiments
- **KINDERHARU** — TypeScript
- **idle_android**, **memo** — Kotlin Android apps
- **webtoon_auto-reading**, **auto-reading** — Kotlin Android readers
- **quell**, **quell-web_pc**, **quell-web_mobile** — Kotlin / JavaScript
- **5towers** — JavaScript
- **Run-n-run** — Unity (web)
- **big-text-magnifier** — Android utility
- **cursor-webgpt_mcp-extension** — TypeScript Cursor / MCP extension
- **[usb-ttl-read-serial-custom](https://github.com/yonghunJeon/usb-ttl-read-serial-custom)** — USB-TTL serial reader (Python, public)
- **[Rand-Res](https://github.com/yonghunJeon/Rand-Res)** — small web project, also at [rand-res.vercel.app](https://rand-res.vercel.app)
- **[yonghunJeon.github.io](https://github.com/yonghunJeon/yonghunJeon.github.io)** — GitHub Pages site

---

## Source access and contact

Flagship and company sources stay private by default. If you are reviewing this for Grok for Builders and need to see the code, please contact me through GitHub and I will grant access (company approval may be required for Safe System repositories).

Contact: [github.com/yonghunJeon](https://github.com/yonghunJeon)

Screenshots not shown here are available on request.
