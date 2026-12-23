# Hi, I'm Yu-Heng (Hank) Huang 👋

AI Engineer & Embedded / ML Systems Developer based in Taipei, Taiwan.  
B.S. in Industrial Engineering and Management, **National Yang Ming Chiao Tung University (NYCU)** — AI R&D in **Prof. Yuan-Fu Liao's Lab**.

🌐 **Portfolio & Interactive Demos**: [yuheng-portfolio](https://ow6z30j8t0knqlgxvyombb1f9x.mausbot.page/)

---

### ⭐ Flagship Project — [VoiceDial](https://github.com/yuheng-66/esp32-voice-dial)
**ESP32-S3 · C / C++ · BLE HID & GATT (IMA ADPCM) · Lock-Free SPSC Audio Ring · Swift / Core Audio**

A pocket wireless voice controller, BLE HID macro pad, and AI quota companion built on a 1.75" round AMOLED touchscreen (`466×466`). Streams 16 kHz mono audio in 86-byte IMA ADPCM frames (`SNR = 34.3 dB`) to a native macOS Core Audio bridge (`48 kHz` via BlackHole 2ch): tap **Mic** to dictate English into Mac, highlight, and tap **GPT** to reformat into structured Markdown checkboxes.

**[🌐 Try Live Simulator](https://yuheng-66.github.io/esp32-voice-dial/)** · **[Repo](https://github.com/yuheng-66/esp32-voice-dial)** · **[Architecture & Wire Protocol](https://github.com/yuheng-66/esp32-voice-dial/blob/main/docs/ARCHITECTURE.md)** · **[▶ Watch 15s Voice Demo](https://github.com/yuheng-66/esp32-voice-dial/raw/refs/heads/main/demo/voicedial.mp4)**

<p align="center"><img src="https://raw.githubusercontent.com/yuheng-66/esp32-voice-dial/main/demo/voicedial.gif" width="720" alt="VoiceDial ESP32-S3 + Mac dual-screen voice-to-checklist demo"></p>

---

### More Featured Projects

<table>
<tr>
<td width="50%" valign="top">

#### 2. [SideCue](https://github.com/yuheng-66/sidecue)
**Electron · Node.js · Gemini · Tailscale**

Real-time English interview captioning, Traditional Chinese (`zh-TW`) translation, and a zero-button iPhone/iPad Safari companion over WireGuard-encrypted Tailscale (`20/20` unit tests).

[Live Simulator](https://yuheng-66.github.io/sidecue/) · [Repo](https://github.com/yuheng-66/sidecue) · [Architecture](https://github.com/yuheng-66/sidecue/blob/main/docs/ARCHITECTURE.md)

<p align="center"><img src="https://raw.githubusercontent.com/yuheng-66/sidecue/main/assets/demo.gif" width="380" alt="SideCue dual-screen demo"></p>
</td>
<td width="50%" valign="top">

#### 3. [AgyQuotaBar](https://github.com/yuheng-66/agy-quota-bar)
**Swift 6 · SwiftUI · macOS 14+**

Native macOS menu bar utility tracking remaining quota, reset countdowns, and unified API-equivalent token costs across multiple Antigravity (Gemini), Codex, and Grok accounts (`13/13` self-tests).

[Repo](https://github.com/yuheng-66/agy-quota-bar) · [Download for Apple Silicon](https://github.com/yuheng-66/agy-quota-bar/releases/latest)

<p align="center"><img src="https://raw.githubusercontent.com/yuheng-66/agy-quota-bar/main/assets/demo.png" width="210" alt="AgyQuotaBar showing quota windows and reset times"></p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### 4. [MLB Statcast Visualizer 3D](https://github.com/yuheng-66/MLB-Statcast-Visualizer-3D)
**React · Three.js · FastAPI · pybaseball**

Interactive baseball analytics platform with real-time 3D pitch trajectory rendering, pitcher-vs-batter matchup timelines, and percentile radar charts.

[Live Demo](https://mlb-statcast-visualizer-3-d.vercel.app) · [Repo](https://github.com/yuheng-66/MLB-Statcast-Visualizer-3D) · [Watch Demo](https://github.com/yuheng-66/MLB-Statcast-Visualizer-3D/raw/refs/heads/main/assets/demo.mp4)

<p align="center"><img src="https://raw.githubusercontent.com/yuheng-66/MLB-Statcast-Visualizer-3D/main/assets/demo.gif" width="560" alt="MLB Statcast Visualizer 3D dashboard"></p>
</td>
</tr>
</table>

---

### Focus Areas
- **Embedded & Hardware-AI Interfaces**: ESP32-S3 firmware, BLE HID + IMA ADPCM audio streaming, lock-free SPSC audio rings, and macOS Core Audio bridges.
- **AI Systems & Developer Tooling**: Real-time speech/translation pipelines, multi-provider LLM telemetry (SwiftUI), and local-first AI agents.
- **Medical AI & Interactive ML**: 3D medical image segmentation, multimodal clinical/omics fusion, and interactive 3D data visualization.

### Tech Stack
- **Embedded & Systems**: ESP32-S3, C / C++17, BLE HID & GATT, PlatformIO, Swift / SwiftUI (macOS), Core Audio
- **ML / AI & Apps**: Python, PyTorch, Hugging Face, Electron / Node.js, TypeScript, React / Three.js, FastAPI
- **Data & Infra**: DuckDB, SQL, Git, Docker, Tailscale
