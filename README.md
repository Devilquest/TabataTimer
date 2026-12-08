<div align="center">

<img src="images/logo-round.png" alt="Tabata Timer Logo" width="100" />

# Tabata Timer

**Customizable Tabata interval timer PWA with Web Audio cues and offline support.**

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](#changelog)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](LICENSE)
[![Live Site](https://img.shields.io/badge/Live%20Site-Visit-10b981.svg)](https://devilquest.github.io/TabataTimer/)
![PWA](https://img.shields.io/badge/PWA-Ready-3b82f6.svg)

**[Open Tabata Timer](https://devilquest.github.io/TabataTimer/)**

</div>

---

## Table of Contents

### General Information
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [How it Works](#how-it-works)

### Technical Deep Dive
- [Getting Started](#getting-started)
- [Architecture & Technologies](#architecture-and-technologies)
- [Browser Compatibility](#browser-compatibility)
- [Credits & Contact](#credits-and-contact)
- [Changelog](#changelog)
- [License](#license)

---

## About the Project

**Tabata Timer** is a client-side Progressive Web App (PWA) for high-intensity interval training (HIIT). A standard Tabata protocol consists of 8 rounds of 20 seconds of exercise followed by 10 seconds of rest (4 minutes total), and all interval durations and round counts can be customized.

The application runs locally in the browser with no ads, accounts, build steps, or external dependencies.

---

## Key Features

- **Configurable Intervals**: Adjusts preparation time, work time, rest time, and number of rounds before starting a session.
- **Procedural Audio Cues**: Synthesizes countdown beeps, phase transition tones, and a completion melody through the Web Audio API without external audio files.
- **Circular Progress Ring**: Displays remaining phase duration using a continuous SVG stroke transition.
- **Dark and Light Themes**: Switches between dark and light color schemes from the header toggle.
- **Persistent Preferences**: Stores interval settings, theme selection, and audio toggle state in `localStorage`.
- **Offline PWA**: Caches static assets with a Service Worker for offline execution and home-screen installation.
- **Screen Wake Lock**: Keeps the display active during workouts on browsers supporting the Screen Wake Lock API.

---

## How it Works

1. **Configure intervals**: Use the `+` and `−` buttons on the setup screen to set **Preparation Time**, **Work Time**, **Rest Time**, and **Number of Rounds**. The summary panel displays the total session duration.
2. **Start the workout**: Click **Start Workout** to begin the countdown and follow the on-screen progress ring and audio cues.
3. **Control the active session**: Use the bottom buttons to pause, resume, skip the current phase, or stop the workout.
4. **Finish or restart**: When all rounds end, select **Start Again!** to repeat the session or **Back to Setup** to change intervals.

> [!TIP]
> On mobile devices, use the browser's **Add to Home Screen** option to install the timer in standalone mode with offline support.

---

## Technical Deep Dive

## Getting Started

### Prerequisites
- **Web Browser**: Modern browser supporting HTML5, CSS3, and the Web Audio API (Chrome, Firefox, Safari, Edge).
- **Local HTTP Server**: Required to register the Service Worker and test offline PWA behavior (optional for basic timer use via `index.html`).

### Installation
1. **Clone the repository**:
   ```bash
   git clone https://github.com/Devilquest/TabataTimer.git
   ```
2. **Navigate to the directory**:
   ```bash
   cd TabataTimer
   ```
3. **Run locally**:
   - **Basic timer only**: Open `index.html` in a browser.
   - **Full PWA and Service Worker support**: Serve the directory over HTTP, since Service Workers do not register over `file://`:
     ```bash
     # Using Python
     python -m http.server 8000

     # Using Node.js
     npx serve .
     ```
4. **Open the application**: Visit `http://localhost:8000` (or the URL printed by `serve`).

---

## Architecture & Technologies <a id="architecture-and-technologies"></a>

### Tech Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Markup** | HTML5 | Semantic single-page shell containing setup, timer, and completion screens. |
| **Styling** | Vanilla CSS3 | Custom properties, light/dark themes, layout, and SVG ring transitions. |
| **Application Logic** | Vanilla JavaScript (ES6+) | State machine, interval timer, DOM updates, and `localStorage` persistence. |
| **Audio Synthesis** | Web Audio API | Programmatic tone generation without bundled audio files. |
| **Offline & Installability** | Service Worker + Web App Manifest | Cache-first static asset caching and standalone PWA installation. |
| **Display Management** | Screen Wake Lock API | Prevents screen sleep during active workouts. |

### Project Structure

```text
.
├── css/
│   └── styles.css          Theme tokens, responsive layout, and ring animations
├── images/
│   ├── favicon.ico         Browser favicon
│   ├── logo-black.png      Header logo for light theme
│   ├── logo-round.png      Rounded brand logo
│   ├── logo-white.png      Header logo for dark theme
│   └── logo.png            PWA manifest and touch icon
├── js/
│   └── main.js             Timer state machine, Web Audio synthesis, and persistence
├── index.html              Single-page application shell
├── manifest.json           PWA metadata, icons, and standalone display configuration
└── sw.js                   Cache-first Service Worker for static assets
```

### Screen Architecture
Three screen containers remain mounted in the DOM and are switched via CSS classes and a 250ms `opacity` fade managed by `switchScreen()`:

- `#configScreen`: Workout configuration (initial active screen).
- `#timerScreen`: Active countdown timer, progress ring, and playback controls.
- `#completedScreen`: Post-workout summary and restart actions.

### Core JavaScript Logic
All application logic resides in `js/main.js`:

- **State Management**: Separates persistent configuration from runtime timer state:
  ```js
  // Static configuration (persisted to localStorage)
  const config = { preparation, work, rest, rounds };

  // Dynamic runtime state (updated every second during a workout)
  let state = { phase, currentRound, timeLeft, paused, interval };
  ```
- **Timer Engine**: Runs a 1-second `setInterval` loop that triggers countdown beeps during the final 3 seconds of a phase, decrements `timeLeft`, and invokes `nextPhase()` at `0`. Phases progress as `[preparation] -> [work] -> [rest] -> [work] -> ... -> [work] -> [completed]`, skipping preparation or rest when set to `0`.
- **Progress Ring Animation**: Animates an SVG `<circle>` via a single linear CSS `stroke-dashoffset` transition spanning the full phase duration:
  ```js
  ring.style.transition = `stroke-dashoffset ${total}s linear`;
  ring.style.strokeDashoffset = 0;
  ```
  On pause, the computed `strokeDashoffset` is captured to freeze the ring; on resume, a new linear transition runs for the remaining `timeLeft`.
- **Web Audio Synthesis**: `playSound(frequency, duration)` connects an `OscillatorNode` to a `GainNode` with an exponential fade-out. The `AudioContext` initializes on the first user gesture to comply with browser autoplay policies.
- **Persistence**: Saves configuration values, theme, and sound state to `localStorage` on change and restores them via `loadPreferences()`.
- **Screen Wake Lock**: Acquires a `WakeLock` during active workouts and releases it when the session finishes or stops.

### Progressive Web App (PWA)
- **`manifest.json`**: Configures application name, icons, theme color, and `standalone` display mode.
- **`sw.js`**: Pre-caches static assets on `install`, serves cached responses first on `fetch` (falling back to network), and removes stale cache versions on `activate`.

---

## Browser Compatibility

| Feature | Chrome | Firefox | Safari | Edge |
| :--- | :---: | :---: | :---: | :---: |
| Core Timer | ✅ | ✅ | ✅ | ✅ |
| Web Audio API | ✅ | ✅ | ✅ | ✅ |
| Service Worker / PWA | ✅ | ✅ | ✅ | ✅ |
| Screen Wake Lock API | ✅ | ✅ | ⚠️ Partial | ✅ |
| CSS Custom Properties | ✅ | ✅ | ✅ | ✅ |

> [!NOTE]
> The Screen Wake Lock API has limited support on some iOS versions. The timer continues operating normally, though the screen may turn off during workouts on unsupported devices.

---

## Credits & Contact <a id="credits-and-contact"></a>

### Authors
- **Devilquest** - *Lead Developer* - [@devilquest](https://github.com/devilquest)

---

## Changelog

### [1.0.0]
- **Added**: Initial release.
  - **Interval configuration**: Customizable preparation, work, rest durations, and round count.
  - **Circular progress ring**: Continuous SVG stroke transition synced to each phase.
  - **Procedural audio cues**: Web Audio API countdown beeps, phase transition tones, and completion melody.
  - **Theme switching**: Dark and light themes persisted in `localStorage`.
  - **Offline PWA support**: Cache-first Service Worker and Web App Manifest for home-screen installation.
  - **Screen Wake Lock**: Prevents device sleep during active workouts.

---

## License
This project is licensed under the [MIT License](LICENSE).

Copyright &copy; 2026 Devilquest.

---

## Donations
**Donations are always greatly appreciated. Thank you for your support!**

<div align="center">
<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>
</div>
