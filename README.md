<div align="center">

<img src="assets/banner-v4.svg" alt="Sayed Ahmed · Dr.AD - AD STUDIO" width="100%" />

<br />

<img src="assets/metrics-v3.svg" alt="Engineering Metrics" width="100%" />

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

> [!IMPORTANT]
> **♿ Accessibility & Async-First Engineering Workflow**
> I have a hearing impairment and do not take voice or video-call interviews. I operate **100% independently and at high velocity** through written channels (GitHub, Slack, Discord, Docs, PRs, Tickets) and welcome **text-based interviews, async technical assessments, or live-captioned/chat evaluations**.

---

## 🧠 Engineering Ecosystem

```mermaid
flowchart LR
    AD["<b>Sayed&nbsp;Ahmed</b><br/>AD&nbsp;STUDIO<br/>Systems · Full&#8209;Stack<br/>Assistive&nbsp;AI"]

    L1["<b>01 · SYSTEMS</b><br/>Rust · C#/.NET&nbsp;8<br/>C++ · Lua"]
    L2["<b>02 · FULL&#8209;STACK</b><br/>React · TypeScript<br/>Android · Cloudflare"]
    L3["<b>03 · ASSISTIVE&nbsp;AI</b><br/>Python · ONNX<br/>Phonetics · Arabic&nbsp;NLU"]

    P1["<b>AD&#8209;DM</b><br/>Native Rust<br/>Download Manager"]
    P2["<b>AD&#8209;Quran</b><br/>GPU&#8209;Accelerated<br/>Windows App"]
    P3["<b>Marsa&nbsp;Matrouh</b><br/>Android · Workers<br/>D1 · QR&nbsp;Crypto"]
    P4["<b>Mira&nbsp;Live</b><br/>Real&#8209;Time AR/EN<br/>Live Captioning"]
    P5["<b>Mira&nbsp;Voice &amp; Nefertiti</b><br/>Impaired Speech<br/>Arabic&nbsp;NLU"]

    AD --> L1 & L2 & L3
    L1 --> P1 & P2
    L2 --> P3
    L3 --> P4 & P5
```

---

## 🚀 Flagship Shipped Products

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎙️ <a href="https://github.com/AboElsid/mira-live">Mira Live</a></h3>
      <p><sub><code>Windows 11 & Android</code> · <code>C#</code> · <code>WPF</code> · <code>.NET 8</code> · <code>Kotlin</code> · <code>Moonshine ONNX</code></sub></p>
      <p>Real-time Arabic &amp; English live captioning built for Discord calls, system audio, and everyday conversations — zero ads, zero paywalls, Obsidian Crimson UI.</p>
      <details>
        <summary><b>▶ Engineering Deep-Dive</b></summary>
        <ul>
          <li><b>Windows Desktop:</b> Captures Discord directly via <b>WASAPI Process Loopback</b>, System Audio, or Mic; supports on-device Moonshine ONNX, headless Web Speech (with custom <b>auto-recovery watchdog &amp; draft rescue</b>), and Azure Speech.</li>
          <li><b>Native Android (Kotlin):</b> On-device offline Egyptian Arabic live captioning with adaptive noise filtering.</li>
          <li><b>Trust &amp; UX:</b> Floating Overlay, instant search, <code>.srt</code> export, public <code>SHA256SUMS.txt</code> verification, zero telemetry.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3>⚡ <a href="https://github.com/AboElsid/AD-DM">AD-DM</a></h3>
      <p><sub><code>Native Windows</code> · <code>Rust</code> · <code>egui</code> · <code>Tokio</code> · <code>Axum</code> · <code>SQLite</code></sub></p>
      <p>Fast, native IDM alternative built in <b>Rust</b> with <code>yt-dlp</code>, <code>FFmpeg</code>, and seamless Chrome/Edge browser integration.</p>
      <details>
        <summary><b>▶ Engineering Deep-Dive</b></summary>
        <ul>
          <li>Resumable multi-part downloads backed by a crash-safe <b>SQLite</b> queue that recovers cleanly across restarts.</li>
          <li>Chrome/Edge extension communicating over a local <b>Axum / Tokio</b> HTTP API.</li>
          <li>Lightweight bilingual <b>English &amp; Arabic</b> native GPU UI built with <b>egui</b>.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📖 <a href="https://github.com/AboElsid/AD-Quran">AD-Quran</a></h3>
      <p><sub><code>Native Windows</code> · <code>Rust</code> · <code>egui</code> · <code>rodio</code></sub></p>
      <p>Lightweight, ad-free GPU-accelerated Windows Quran &amp; Islamic Podcasts player — zero WebView2 bloat.</p>
      <details>
        <summary><b>▶ Engineering Deep-Dive</b></summary>
        <ul>
          <li>114 surahs × 20 reciters with offline favorites caching, audio enhancer, and Discord Rich Presence.</li>
          <li>Smart <b>adaptive Khatma planner</b> that recalculates daily reading if you miss a day.</li>
          <li>Azkar counter, Arabic-normalized search, and prayer-time tray notifications.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3>🌊 <a href="https://marsa-matrouh.site">Marsa Matrouh</a></h3>
      <p><sub><code>Android & Edge</code> · <code>Java</code> · <code>TypeScript</code> · <code>Cloudflare Workers</code> · <code>Hono</code> · <code>D1</code> · <code>R2</code></sub></p>
      <p>Full end-to-end production platform combining a native Android client with a globally distributed Cloudflare Edge backend.</p>
      <details>
        <summary><b>▶ Engineering Deep-Dive</b></summary>
        <ul>
          <li>Native Android client with offline caching and resilient background workers.</li>
          <li>Edge API powered by <b>Cloudflare Workers + Hono + D1 (SQLite) + R2</b>.</li>
          <li>InstaPay-style QR payment verification secured with <b>PBKDF2 / AES-GCM</b>.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🗣️ Mira Voice Interface <i>(Assistive AI)</i></h3>
      <p><sub><code>On-Device AI</code> · <code>Python</code> · <code>C++</code> · <code>Computational Phonetics</code> · <code>IoT</code></sub></p>
      <p>Solo-built voice command engine enabling people with speech impairments (lisps, rhotacism, cleft palate, cerebral palsy) to use voice commands mainstream engines reject.</p>
      <details>
        <summary><b>▶ Engineering Deep-Dive</b></summary>
        <ul>
          <li><b>Phonetic-distance matching</b> using weighted edit-distance over articulatory features + per-speaker consistency guard.</li>
          <li>Full Arabic normalization (diacritics, hamza, ta-marbuta), 100% on-device privacy, lightweight <b>C++</b> Windows taskbar UI.</li>
          <li>Smart-home control (<b>Broadlink IR / Tuya</b>) and a <b>28-case regression suite</b>.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3>🏛️ Nefertiti <i>(Active R&amp;D)</i></h3>
      <p><sub><code>Offline AI</code> · <code>Python</code> · <code>Knowledge Graphs</code> · <code>Arabic NLU</code></sub></p>
      <p>Exploring whether a pure <b>neuro-symbolic architecture</b> (not an LLM wrapper) can hold memory-aware Egyptian Arabic conversations offline on CPU.</p>
      <details>
        <summary><b>▶ Engineering Deep-Dive</b></summary>
        <ul>
          <li>~90 modular components with Franco-Arabic normalization + Arabic stemming pipeline.</li>
          <li>Custom Egyptian dialect lexicon scaled from <b>7.5k → 91k+ entries</b>.</li>
          <li>Deterministic, inspectable reasoning with zero cloud API dependency.</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

---

## ⏳ Engineering Timeline (`2007 → Present`)

| Era | Milestone |
| :--- | :--- |
| **`2007`** | Touched my first line of code — started tinkering with software, systems, and reverse-engineering workflows. |
| **`2010`** | Shipped real multiplayer game scripts in **Lua** (`MTA:SA`) — where my systems & event-driven mindset began. |
| **`2013–2014`** | Went all-in on software engineering (`2013`) and delivered my first paid freelance client contract (`2014`). |
| **`2018–2022`** | Built **AD WATCH** (3-year commercial FiveM wearable-OS platform in `Lua / JS / SQL` with lock screen, app store, SOS/vitals, 3 languages) & **Custom Tebex Store Engines** (4 years of bespoke `Twig / SCSS / JS` storefronts) + real-time earthquake & scoreboard systems. |
| **`2022–Present`** | Founded **AD STUDIO** — shipping native **Rust / C# / C++** desktop apps, **React / Cloudflare Edge** platforms, **Native Android** apps, and **on-device Arabic Assistive AI**. |

---

## 🛠️ Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **01 · Systems & Native** | ![Rust](https://img.shields.io/badge/Rust-1E0D11?style=for-the-badge&logo=rust&logoColor=FF334B) ![C#](https://img.shields.io/badge/C%23_%2F_.NET_8-1E0D11?style=for-the-badge&logo=dotnet&logoColor=FF334B) ![C++](https://img.shields.io/badge/C%2B%2B-1E0D11?style=for-the-badge&logo=cplusplus&logoColor=FF334B) ![Lua](https://img.shields.io/badge/Lua-1E0D11?style=for-the-badge&logo=lua&logoColor=FF334B) |
| **02 · Frontend & Mobile** | ![React](https://img.shields.io/badge/React-1E0D11?style=for-the-badge&logo=react&logoColor=FF334B) ![TypeScript](https://img.shields.io/badge/TypeScript-1E0D11?style=for-the-badge&logo=typescript&logoColor=FF334B) ![Android](https://img.shields.io/badge/Android_(Kotlin%2FJava)-1E0D11?style=for-the-badge&logo=android&logoColor=FF334B) |
| **03 · Backend, Edge & Data** | ![Node.js](https://img.shields.io/badge/Node.js-1E0D11?style=for-the-badge&logo=nodedotjs&logoColor=FF334B) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-1E0D11?style=for-the-badge&logo=cloudflare&logoColor=FF334B) ![Hono](https://img.shields.io/badge/Hono-1E0D11?style=for-the-badge&logo=hono&logoColor=FF334B) ![SQLite](https://img.shields.io/badge/SQLite_%2F_D1-1E0D11?style=for-the-badge&logo=sqlite&logoColor=FF334B) |
| **04 · AI, NLU & Scripting** | ![Python](https://img.shields.io/badge/Python-1E0D11?style=for-the-badge&logo=python&logoColor=FF334B) ![PHP](https://img.shields.io/badge/PHP-1E0D11?style=for-the-badge&logo=php&logoColor=FF334B) |

---

<div align="center">

### 📫 Let's Build Something Real

[![Portfolio](https://img.shields.io/badge/Portfolio-dev.ad--studios.site-FF334B?style=for-the-badge&labelColor=161012)](https://dev.ad-studios.site/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-in%2Fadstudios-1E0D11?style=for-the-badge&logo=linkedin&logoColor=FF334B)](https://www.linkedin.com/in/adstudios)
[![Email](https://img.shields.io/badge/Email-aboelsid00@gmail.com-1E0D11?style=for-the-badge&logo=gmail&logoColor=FF334B)](mailto:aboelsid00@gmail.com)

<br />

**AD STUDIO** · Built for speed, privacy, and accessibility.  
*Arabic (Native) · English (Professional, written & technical)*

</div>
