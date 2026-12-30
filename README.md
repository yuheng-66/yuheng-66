# Yu-Heng Huang

Taipei, Taiwan · B.S. Industrial Engineering & Management, NYCU.

I build embedded hardware interfaces, edge ML benchmarks, and small macOS tools I use every day.  
[Portfolio](https://ow6z30j8t0knqlgxvyombb1f9x.mausbot.page/)

---

## Selected Work

### [VoiceDial](https://github.com/yuheng-66/esp32-voice-dial)
Wireless voice controller, BLE HID macro pad, and AI quota companion on an ESP32-S3 1.75" round AMOLED (`466×466`). Streams 16 kHz mono audio in 86-byte IMA ADPCM frames (`34.3 dB` SNR) into a native Swift / Core Audio receiver on macOS.

[Live Simulator](https://yuheng-66.github.io/esp32-voice-dial/) · [30s Film](https://github.com/yuheng-66/esp32-voice-dial/raw/refs/heads/main/demo/voicedial-cinetic.mp4) · [Architecture](https://github.com/yuheng-66/esp32-voice-dial/blob/main/docs/ARCHITECTURE.md)

<p align="center">
  <img src="https://raw.githubusercontent.com/yuheng-66/esp32-voice-dial/main/demo/voicedial-cinetic.gif" width="760" alt="VoiceDial v2 Orbit AMOLED UI and macOS BLE audio demo">
</p>

### [EdgeWafer-AD](https://github.com/yuheng-66/edgewafer-ad)
Compound semiconductor wafer defect inspection and OOD detection benchmark on MixedWM38 (`38,015` wafers) and WM-811K (`60,519` lot-aware wafers). Hits `0.9892` 3-seed Macro-F1, `0.9918` unseen OOD AUROC (`0.58%` FPR@95TPR), `0.9079` zero-leakage WM-811K Defect-8 F1, and `10.71 MB` Static QDQ INT8 (`up to 493 wafers/s` on CPU).

[Live Inspector](https://yuheng-66.github.io/edgewafer-ad/) · [Repo](https://github.com/yuheng-66/edgewafer-ad) · [Demo MP4](https://github.com/yuheng-66/edgewafer-ad/raw/refs/heads/main/demo/edgewafer-demo.mp4)

<p align="center">
  <img src="https://raw.githubusercontent.com/yuheng-66/edgewafer-ad/main/demo/edgewafer-demo.gif" width="760" alt="EdgeWafer-AD wafer maps, Grad-CAM attribution, ONNX INT8 speedup, and OOD detection">
</p>

---

## Other Tools

- [**SideCue**](https://github.com/yuheng-66/sidecue) — Real-time `EN → zh-TW` meeting captioner on Mac with an iPhone/iPad Safari companion over Tailscale. ([Simulator](https://yuheng-66.github.io/sidecue/))
- [**AgyQuotaBar**](https://github.com/yuheng-66/agy-quota-bar) — Native SwiftUI macOS menu bar app tracking remaining quotas, reset windows, and token usage across Gemini and Codex accounts. ([Releases](https://github.com/yuheng-66/agy-quota-bar/releases/latest))
- [**MLB Statcast Visualizer 3D**](https://github.com/yuheng-66/MLB-Statcast-Visualizer-3D) — Interactive 3D pitch trajectory renderer and batter/pitcher analytics built with React, Three.js, and FastAPI. ([Live Demo](https://mlb-statcast-visualizer-3-d.vercel.app))
