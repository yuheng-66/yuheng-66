# Hi, I'm Yu-Heng (Hank) Huang 👋

AI Engineer & Embedded / ML Systems Developer based in Taipei, Taiwan.  
B.S. in Industrial Engineering and Management, **National Yang Ming Chiao Tung University (NYCU)** — AI R&D in **Prof. Yuan-Fu Liao's Lab**.

🌐 **Portfolio & Interactive Demos**: [yuheng-portfolio](https://ow6z30j8t0knqlgxvyombb1f9x.mausbot.page/)

---

### ⭐ Flagship 1 — [EdgeWafer-AD](https://github.com/yuheng-66/edgewafer-ad)
**PyTorch · ONNX Runtime (INT8) · Semiconductor Wafer Inspection · OOD Detection · Grad-CAM**

End-to-end semiconductor wafer compound-defect benchmark on **MixedWM38 (38,015 wafers)**: compares ResNet-18 (`0.9715` Macro-F1) vs. ConvNeXt-Atto (`3.38M` params), achieves **3.75× CPU speedup & -74.9% size (`10.72 MB`, `444 wafers/s`)** via Static QDQ INT8 + threshold calibration (`0.9740` Macro-F1), and detects **17,000 unseen 3+/4-mix OOD defects** at **AUROC `0.9795`** (`FPR@95TPR 14.2%` vs. `71.4%` for naive MSP).

**[🌐 Live Wafer & Grad-CAM Inspector](https://yuheng-66.github.io/edgewafer-ad/)** · **[Repo](https://github.com/yuheng-66/edgewafer-ad)** · **[▶ Watch 12s Demo](https://github.com/yuheng-66/edgewafer-ad/raw/refs/heads/main/demo/edgewafer-demo.mp4)**

<p align="center"><img src="https://raw.githubusercontent.com/yuheng-66/edgewafer-ad/main/demo/edgewafer-demo.gif" width="760" alt="EdgeWafer-AD real wafer maps, Grad-CAM attribution, ONNX INT8 speedup, and unseen OOD detection"></p>

---

### ⭐ Flagship 2 — [VoiceDial](https://github.com/yuheng-66/esp32-voice-dial)
**ESP32-S3 · C / C++ · BLE HID & GATT (IMA ADPCM) · Lock-Free SPSC Audio Ring · Swift / Core Audio**

A pocket wireless voice controller, BLE HID macro pad, and AI quota companion built on a 1.75" round AMOLED touchscreen (`466×466`). Streams 16 kHz mono audio in 86-byte IMA ADPCM frames (`SNR = 34.3 dB`) to a native macOS Core Audio bridge (`48 kHz` via BlackHole 2ch): tap **Mic** to dictate English into Mac, highlight, and tap **GPT** to reformat into structured Markdown checkboxes.

**[🌐 Try Live Simulator](https://yuheng-66.github.io/esp32-voice-dial/)** · **[Repo](https://github.com/yuheng-66/esp32-voice-dial)** · **[Architecture & Wire Protocol](https://github.com/yuheng-66/esp32-voice-dial/blob/main/docs/ARCHITECTURE.md)** · **[▶ Watch 15s Voice Demo](https://github.com/yuheng-66/esp32-voice-dial/raw/refs/heads/main/demo/voicedial.mp4)**

<p align="center">
  <img src="https://raw.githubusercontent.com/yuheng-66/esp32-voice-dial/main/demo/voicedial.gif" width="520" alt="VoiceDial ESP32-S3 + Mac dual-screen voice-to-checklist demo">
  &nbsp;
  <img src="https://raw.githubusercontent.com/yuheng-66/esp32-voice-dial/main/demo/hardware-demo.gif" width="225" alt="VoiceDial real ESP32-S3 hardware close-up">
</p>

---

### More Featured Projects

<table>
<tr>
<td width="50%" valign="top">

#### 3. [SideCue](https://github.com/yuheng-66/sidecue)
**Electron · Node.js · Gemini · Tailscale**

Local-first real-time bilingual meeting & lecture captioner (`EN → zh-TW`) with a zero-button iPhone/iPad Safari companion over WireGuard-encrypted Tailscale (`20/20` unit tests).

[Live Simulator](https://yuheng-66.github.io/sidecue/) · [Repo](https://github.com/yuheng-66/sidecue) · [Architecture](https://github.com/yuheng-66/sidecue/blob/main/docs/ARCHITECTURE.md)

<p align="center"><img src="https://raw.githubusercontent.com/yuheng-66/sidecue/main/assets/demo.gif" width="380" alt="SideCue dual-screen demo"></p>
</td>
<td width="50%" valign="top">

#### 4. [AgyQuotaBar](https://github.com/yuheng-66/agy-quota-bar)
**Swift 6 · SwiftUI · macOS 14+**

Native macOS menu bar utility tracking remaining quota, reset countdowns, and unified API-equivalent token costs across multiple Antigravity (Gemini), Codex, and Grok accounts (`13/13` self-tests).

[Repo](https://github.com/yuheng-66/agy-quota-bar) · [Download for Apple Silicon](https://github.com/yuheng-66/agy-quota-bar/releases/latest)

<p align="center"><img src="https://raw.githubusercontent.com/yuheng-66/agy-quota-bar/main/assets/demo.png" width="210" alt="AgyQuotaBar showing quota windows and reset times"></p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### 5. [MLB Statcast Visualizer 3D](https://github.com/yuheng-66/MLB-Statcast-Visualizer-3D)
**React · Three.js · FastAPI · pybaseball**

Interactive baseball analytics platform with real-time 3D pitch trajectory rendering, pitcher-vs-batter matchup timelines, and percentile radar charts.

[Live Demo](https://mlb-statcast-visualizer-3-d.vercel.app) · [Repo](https://github.com/yuheng-66/MLB-Statcast-Visualizer-3D) · [Watch Demo](https://github.com/yuheng-66/MLB-Statcast-Visualizer-3D/raw/refs/heads/main/assets/demo.gif)

<p align="center"><img src="https://raw.githubusercontent.com/yuheng-66/MLB-Statcast-Visualizer-3D/main/assets/demo.gif" width="560" alt="MLB Statcast Visualizer 3D dashboard"></p>
</td>
</tr>
</table>

---

### Focus Areas
- **Edge ML & Semiconductor AI**: Multi-label wafer defect inspection, ONNX Runtime INT8 quantization, OOD anomaly detection, probability calibration, and Grad-CAM interpretability.
- **Embedded & Hardware-AI Interfaces**: ESP32-S3 firmware, BLE HID + IMA ADPCM audio streaming, lock-free SPSC audio rings, and macOS Core Audio bridges.
- **AI Systems & Medical AI**: Real-time speech/translation pipelines, 3D medical image segmentation, and interactive ML diagnostics.

### Tech Stack
- **ML / Edge AI**: Python, PyTorch, timm, ONNX Runtime (INT8/QDQ), scikit-learn, Grad-CAM
- **Embedded & Systems**: ESP32-S3, C / C++17, BLE HID & GATT, PlatformIO, Swift / SwiftUI (macOS), Core Audio
- **Apps & Data**: Electron / Node.js, TypeScript, React / Three.js, FastAPI, Git, Docker, Tailscale
