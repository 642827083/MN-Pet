<p align="center">
  <img src="assets/readme-banner.webp" alt="MN Pet: a floating pet, focus timer, and a calendar of study sessions" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="Noncommercial License" src="https://img.shields.io/badge/license-Noncommercial-285dc5?style=flat-square"></a>
  <a href="https://github.com/642827083/MN-Pet/releases/latest"><img alt="Release 1.0.3" src="https://img.shields.io/badge/release-v1.0.3-285dc5?style=flat-square"></a>
  <img alt="MarginNote 4.5.0+" src="https://img.shields.io/badge/MarginNote-4.5.0%2B-142344?style=flat-square">
  <img alt="macOS | iPadOS" src="https://img.shields.io/badge/platform-macOS%20%7C%20iPadOS-1d2a4a?style=flat-square">
</p>

<p align="center"><a href="README.md">简体中文</a> · <b>English</b></p>

<h1 align="center">MN Pet</h1>

**MN Pet** is a standalone virtual pet extension for MarginNote. Keep a draggable pet in your study window, start a focus timer, and track time by subject along with your focus streak.

## ✨ Features

| Feature | What it does |
| --- | --- |
| **Custom virtual pets** | Switch pets, import and crop images, or import animated `.mnpet` packs. Drag or tap the pet to interact with it. |
| **Animations during focus sessions** | Pet packs can play different animations when idle, focusing, resting, or being dragged. Missing animations fall back to idle. |
| **Timer bubble and event countdown** | Tap the pet to see the timer and the days remaining until a custom event. Use the three-line button to open the timer panel. |
| **Three timer modes** | Use a countdown, a Pomodoro timer, or a stopwatch. Record sessions by subject and save presets. |
| **Focus statistics** | Review today, the last 7 days, or the last 30 days, with time by subject and a focus-streak heatmap. The heatmap shows up to 53 weeks on wide panels and keeps recent dates visible in narrow layouts. |

## 🚀 Installation

1. Use **MarginNote 4.5.0 or later** and turn on **Allow uncertified extensions** in the extension settings.
2. Download the latest **.mnaddon** from [GitHub Releases](https://github.com/642827083/MN-Pet/releases/latest), open it with MarginNote, and follow the prompts.
3. Open a study window and click **MN Pet** in the extension toolbar to open settings.

## 🧭 Quick reference

| To do this | Use these controls |
| --- | --- |
| **Switch or import a pet** | Select a character in **Pet** settings or import an image or a `.mnpet` pack. |
| **Start a focus session** | Use the three-line button by the pet. Choose countdown, Pomodoro, or stopwatch, choose a subject, and start. |
| **Set an important date** | Set a name and date at the bottom of **Timer** settings. Tap the pet to see the event countdown. |
| **Review study time** | Open **Statistics** and change the date range or chart type to review subject totals and your focus streak. |

## 🔒 Data and limitations

- Pet files, timers, and statistics are stored locally in the `MN-Pet` folder under MarginNote's documents directory.
- The timer tracks elapsed time after you dismiss the bubble, hide the pet, or close the panel. Background notifications can be delayed. The timer reconciles when MarginNote returns to the foreground.

## 🛠 Development

```bash
npm ci
npm run check
npm test
npm run build
npm run build:release
```

The development build creates `MN Pet Test.mnaddon`. The release build creates `MN Pet-v<version>.mnaddon` and stops if the installer already exists. Touch gestures, file selection, and window behavior still need verification in MarginNote on a device.

Third-party asset sources and terms are documented for the [bubble artwork](assets/pet-bubble/SOURCE.md), [pet artwork](assets/pet/SOURCE.md), and [toolbar icons](assets/toolbar/SOURCE.md).

## 🙏 Acknowledgments

- [mn-docs](https://mn-docs.museday.top), the community-maintained MarginNote extension API documentation.
- The MarginNote team and the [MarginNote Chinese community](https://bbs.marginnote.com.cn).

## 📄 License

[Noncommercial License](LICENSE) © 2026 [Joe233333](https://github.com/642827083).
