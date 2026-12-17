# Hank Voice Dial

I wanted to start dictation without reaching for my keyboard. I built a round ESP32-S3 controller that sends a shortcut and microphone audio to my Mac over Bluetooth.

![Home screen, focus timer and task selection](hank.gif)

[Download the 18-second MP4](https://github.com/yuheng-66/yuheng-66/raw/refs/heads/main/demo/hank.mp4)

The yellow rings represent taps. At 0:02 the timer opens. At 0:05 the task list opens. At 0:07 I check off the Bluetooth test, then select the next task. At 0:12 I pause, resume and return home.

This UI simulation uses sample tasks and a custom animated graphic. It runs without a live microphone or Bluetooth connection. The firmware and Mac receiver are private.

## How the hardware works

- **Input** — The touchscreen sends keyboard shortcuts over BLE HID. A separate GATT stream carries 16 kHz mono audio compressed with IMA ADPCM.
- **Mac receiver** — I wrote a Swift receiver to decode the packets and feed 48 kHz stereo audio into BlackHole via Core Audio. Dictation software can select it as a microphone.
- **Testing** — I tested the receiver with synthetic packets, including invalid and truncated data. The animation demonstrates navigation only. It cannot establish wireless latency or battery life.
