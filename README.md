<div align="center">

<img src="https://raw.githubusercontent.com/AboElsid/Sayed-Ahmed/main/assets/banner.svg?v=2" alt="Sayed Ahmed · Dr.AD - AD STUDIO" width="100%" />

<br /><br />

[![Portfolio](https://img.shields.io/badge/Portfolio-dev.ad--studios.site-FF334B?style=for-the-badge&labelColor=161012&logo=googlechrome&logoColor=FF334B)](https://dev.ad-studios.site/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-adstudios-1E0D11?style=for-the-badge&logo=linkedin&logoColor=FF334B)](https://www.linkedin.com/in/adstudios)
[![Email](https://img.shields.io/badge/Email-aboelsid00@gmail.com-1E0D11?style=for-the-badge&logo=gmail&logoColor=FF334B)](mailto:aboelsid00@gmail.com)
[![Discord](https://img.shields.io/badge/Discord-ad__studios2-1E0D11?style=for-the-badge&logo=discord&logoColor=FF334B)](https://discord.com)

![Location](https://img.shields.io/badge/Egypt-UTC%2B2-2D141A?style=flat-square)
![Availability](https://img.shields.io/badge/Open_to-Remote_Full--Time_%2F_Contract-B91C1C?style=flat-square)
![Workflow](https://img.shields.io/badge/Communication-100%25_Written_%2F_Async-2D141A?style=flat-square)
![Shipping Since](https://img.shields.io/badge/Paid_Work_Since-2014-2D141A?style=flat-square)

</div>

---

## 👋 About Me

I'm **Sayed Ahmed** (`Dr.AD · AD STUDIO`) — a self-taught software engineer building **fast, native, offline-first software, React & Edge platforms, and assistive voice/captioning systems**.

- Touched my first line of code in **2007**, shipped real multiplayer scripts in **2010** (Lua for MTA:SA), went all-in on software engineering in **2013**, and took my first paid freelance contract in **2014**.
- Strongest at **deep, self-directed technical engineering** — taking complex products solo from architecture and low-level OS APIs (WASAPI, native Rust GPU UI, on-device ONNX/phonetic engines) to polished production releases.
- Currently looking for a **Remote Full-Time or Contract** engineering team with strong code review and engineering culture.

> **♿ Accessibility & Async-First Workflow:**
> I have a hearing impairment and do not take voice or video-call interviews. I operate 100% independently and at high velocity through written channels (GitHub, Slack, Discord, Docs, Tickets) and welcome **text-based interviews, async technical assessments, or live-captioned/chat evaluations**.

---

## 🚀 Flagship Shipped Products

### 1. [Mira Live](https://github.com/AboElsid/mira-live) · `Windows 11 & Android`
> Real-time Arabic & English live captioning built for Discord calls, system audio, and everyday conversations — zero ads, zero paywalls, Obsidian Crimson UI.

- **Windows Desktop (`C# / WPF / .NET 8`):** Captures Discord directly via **WASAPI Process Loopback**, full **System Audio**, or Microphone; supports on-device Moonshine ONNX, headless Chrome/Edge Web Speech (with custom **auto-recovery watchdog & draft rescue**), and Azure Speech; includes Floating Overlay mode, instant search, and `.srt` export.
- **Native Android (`Kotlin`):** On-device offline Egyptian Arabic live captioning with adaptive noise filtering and unified Obsidian Crimson branding.
- **Security:** Public `SHA256SUMS.txt` release verification & zero telemetry.

---

### 2. [AD-DM](https://github.com/AboElsid/AD-DM) · `Native Windows Download Manager`
> Fast, native IDM alternative built in **Rust** with `yt-dlp`, `FFmpeg`, and Chrome/Edge browser integration.

- Resumable multi-part downloads with a crash-safe **SQLite** queue that recovers cleanly after restarts.
- Seamless Chrome/Edge browser extension communicating over a local **Axum / Tokio** API.
- Bilingual **English & Arabic** native UI with **egui**.

---

### 3. [AD-Quran](https://github.com/AboElsid/AD-Quran) · `Native GPU Quran & Podcasts App`
> Lightweight, ad-free Windows Quran & Islamic Podcasts player built in **Rust + egui + rodio** — no WebView2 bloat.

- 114 surahs × 20 reciters with offline favorites caching, audio enhancer, and Discord Rich Presence.
- Smart **adaptive Khatma planner** (automatically recalculates remaining daily reading if you miss a day), Azkar counter, Arabic-normalized search, and prayer-time tray notifications.

---

### 4. Mira Voice Interface · `Assistive AI for Impaired Speech (2022–Present)`
> Solo-built assistive voice command engine enabling people with speech impairments (lisps, rhotacism, cleft palate, cerebral palsy) to use voice commands mainstream engines reject.

- **Phonetic-distance matching** using weighted edit-distance over articulatory features instead of brittle exact-word matching, plus a per-speaker consistency guard against false triggers.
- Full Arabic normalization (diacritics, hamza, ta-marbuta), 100% on-device for privacy, lightweight **C++** Windows taskbar UI, smart-home control (**Broadlink IR / Tuya**), and a **28-case regression suite**.

---

### 5. [Marsa Matrouh](https://marsa-matrouh.site) · `Android App & Edge Backend`
> Full end-to-end production build: native Android client (**Java**) with offline caching & background workers, backed by **Cloudflare Workers + Hono + D1 (SQLite) + R2**, featuring an InstaPay-style QR payment flow secured with **PBKDF2 / AES-GCM**.

---

## 🔬 Active R&D

- **Nefertiti — Offline Neuro-Symbolic Conversational Engine (`Python · Knowledge Graphs`):** Exploring whether a pure neuro-symbolic architecture (not an LLM wrapper) can hold memory-aware Egyptian Arabic conversations offline on CPU — ~90 modules, dialect-lexicon pipeline (Franco-Arabic + stemming), lexicon scaled from **7.5k → 91k entries**.

---

## 🎮 Commercial & Freelance Track Record (`2014–Present`)

- **AD WATCH (3 years):** Large-scale commercial FiveM wearable-OS platform — lock screen, control centre, app store, SOS/vitals, vehicle remote, SQL-backed multiplayer sync, 3-language support.
- **Custom Tebex Store Engines (4 years):** Bespoke Twig / HTML / SCSS / JS store templates for international gaming communities.
- **Real-Time & Data Systems:** Live in-game kills/deaths scoreboard overlay, multi-source earthquake early-warning wave estimator, custom WordPress themes (PHP), and a self-hosted streaming platform with custom player.

---

## 🛠️ Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Systems & Desktop** | `Rust` · `egui` · `Tokio` · `Axum` · `rodio` · `C# / WPF (.NET 8)` · `C++` · `WASAPI` |
| **Backend & Edge** | `TypeScript` · `Cloudflare Workers` · `Hono` · `Node.js` · `D1 / SQLite` · `R2` · `REST APIs` · `Web Crypto` |
| **Mobile & Frontend** | `React` · `TypeScript` · `Native Android (Kotlin / Java)` · `HTML5` · `CSS3 / SCSS` · `Twig` · `RTL & Bilingual UI` · `WCAG` |
| **AI, NLU & Scripting** | `Python` · `Arabic NLU` · `Computational Phonetics` · `Knowledge Graphs` · `Lua` · `PHP` · `IoT (Broadlink IR, Tuya)` |

---

## 📫 Let's Build Something Real

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-dev.ad--studios.site-FF334B?style=for-the-badge&labelColor=161012)](https://dev.ad-studios.site/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-in%2Fadstudios-1E0D11?style=for-the-badge&logo=linkedin&logoColor=FF334B)](https://www.linkedin.com/in/adstudios)
[![Email](https://img.shields.io/badge/Email-aboelsid00@gmail.com-1E0D11?style=for-the-badge&logo=gmail&logoColor=FF334B)](mailto:aboelsid00@gmail.com)

*Arabic (Native) · English (Professional, written & technical)*

</div>
