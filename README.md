# Quiz Maker — Documentation

> PSC practice quiz video generator. Paste your questions, get a shareable video.

---

## Table of Contents

1. [User Guide](#1-user-guide)
   - [Quick Start](#quick-start)
   - [Quiz Data Format](#quiz-data-format)
   - [Generation Process](#generation-process)
   - [Output File](#output-file)
   - [Tips & Best Practices](#tips--best-practices)
2. [Architecture](#2-architecture)
   - [Overview](#overview)
   - [Rendering Pipeline](#rendering-pipeline)
   - [Audio Engine](#audio-engine)
   - [Recording Pipeline](#recording-pipeline)
   - [Data Flow Diagram](#data-flow-diagram)
3. [Customisation Reference](#3-customisation-reference)

---

## 1. User Guide

### Quick Start

1. Open `index.html` in a Chromium-based browser (Chrome, Edge, Brave).
   > Firefox is not recommended — `MediaRecorder` MP4 support varies.
2. The textarea is pre-filled with sample questions. Replace the content with your own quiz data (see format below).
3. Click the **Settings** gear button to choose your **Theme**, **Falling ? background**, and **Video Format** (`9:16` or `16:9`).
4. *(Optional)* Paste a **Gemini TTS API Key** and click **Generate Voiceover** if you want AI narration (`Orus` voice via `gemini-2.5-flash-preview-tts`). Leave blank for SFX-only video.
5. Click **Preview** to watch and listen to the quiz in a popup (with **timeline scrubbing**, **-5s / +5s** skip, **Play/Pause**, **Replay**, and export buttons), or click **Download MP4** / **Generate WebM** directly.
6. Exports run silently in the background and play a completion chime when the file downloads.

---

### Quiz Data Format

The textarea expects a JavaScript array assigned to `const quizData`. Each item in the array is one question.

```js
const quizData = [
  {
    q: "Your question text here",
    options: ["Option A", "Option B", "Option C", "Option D"],
    correct: 0, // zero-based index of the correct option
  },
  {
    q: "Second question",
    options: ["Apple", "Banana", "Mango", "Grape"],
    correct: 2, // "Mango" is correct
  },
];
```

| Field     | Type     | Description                                              |
| --------- | -------- | -------------------------------------------------------- |
| `q`       | `string` | The question text. Supports Malayalam and other Unicode. |
| `options` | `array`  | Exactly 4 answer choices.                                |
| `correct` | `number` | Index (0–3) of the correct answer.                       |

> The app uses `eval()` internally to parse the data, so standard JS array syntax is required.

---

### Generation Process

Each question goes through four phases automatically:

| Phase              | Duration                          | What happens                                                       |
| ------------------ | --------------------------------- | ------------------------------------------------------------------ |
| **Typing**         | ~50 ms per character + 1.5s hold  | Question text types out character by character with keyboard sound |
| **Options reveal** | 1 second                          | All four answer boxes appear                                       |
| **Countdown**      | 3 seconds                         | A 3-2-1 timer ticks down with audio beeps                          |
| **Answer reveal**  | 2.5 seconds                       | Correct answer box highlights green                                |

When **Gemini TTS Voiceover** is enabled, the post-typing hold and answer reveal durations automatically extend to match each spoken question and answer clip so voiceover never overlaps the countdown or next question.

---

### Optional Gemini TTS Voiceover

1. Paste your Gemini API key into the **Gemini TTS API Key** field (saved locally in `localStorage`; leave blank for SFX-only video).
2. Click **Generate Voiceover** to narrate the current `quizData` (you can click **Cancel** at any time while generating).
3. The app calls `gemini-2.5-flash-preview-tts` (`Orus` voice) in two separate requests—one for questions and one for answers—trims silence, segments phrases using Malayalam speech weighting and RMS energy valley snapping, and locks each clip to the quiz timeline so answers are never spoken before they appear.
4. Click **Clear VO** at any time to revert to SFX-only mode. **Preview**, **Download MP4**, and **Generate WebM** only use voiceover if you have generated it—otherwise they run immediately in SFX-only mode.

---

### Output File

- **Format:** MP4 (H.264/AVC + AAC via WebCodecs & `mp4-muxer`), with automatic `MediaRecorder` fallback (MP4/WebM)
- **Resolution:** 1080 × 1920 pixels (9:16) or 1920 × 1080 pixels (16:9)
- **Frame rate:** 30 FPS
- **Bitrate:** 6 Mbps (MP4 WebCodecs) / 8 Mbps (MediaRecorder)
- **Audio:** Mixed stereo from the Web Audio API (`OfflineAudioContext` for MP4, live `AudioContext` for WebM)
- **Filename:** `Quiz_HD_<timestamp>.mp4` (or `.webm` on fallback)

---

### Tips & Best Practices

- **Use Download MP4 for best reliability.** WebCodecs + `mp4-muxer` renders frames deterministically off the timeline with `OfflineAudioContext` audio mixing, preventing dropped frames or A/V drift.
- **Keep the tab focused for WebM.** When using **Generate WebM** (or the `MediaRecorder` fallback), browsers throttle background tabs and release the screen wake lock when hidden.
- **Use short questions.** Very long question strings will increase per-question duration because the typing phase scales with character count.
- **Fonts & Themes.** _Noto Sans Malayalam_ is bundled in `fonts/`. Choose from built-in themes, custom colours, or the falling `?` background toggle.
- **Batch generation.** Paste all your questions in one run. Each generation is one continuous video, so it is more efficient than generating questions individually.

---

## 2. Architecture

### Overview

Quiz Maker is a single-file web application (`index.html`). It has no build step, no server, and no external runtime dependencies beyond CDN-loaded fonts and Tailwind CSS. All video encoding happens entirely in the browser using standard Web APIs.

```
index.html
├── <head>         — Tailwind CSS (CDN), Noto Sans Malayalam (Google Fonts)
├── #ui-setup      — Input panel (textarea + generate button)
├── #ui-render     — Live preview canvas + status text
├── <style>        — Minimal custom CSS (layout, canvas, badge)
└── <script>       — All application logic (~300 lines)
```

---

### Rendering Pipeline

```
quizData array
      │
      ▼
startQuizProcess()          ← async loop over each question
      │
      ├── Typing phase       → render() called per character  ─┐
      ├── Options phase      → render() called once            │  Canvas 2D API
      ├── Countdown phase    → render() called per tick        │  (1080 × 1920)
      └── Answer phase       → render() called once           ─┘
                                                                │
                                                                ▼
                                                    canvas.captureStream(30)
                                                    (live 30 FPS video track)
```

The `render()` function draws a complete frame on every call:

1. White background fill
2. `QUESTION N / TOTAL` label (top)
3. Question text with word-wrapping (`drawWrappedText`)
4. Option boxes with `roundRect` — highlighted green when `ansIdx` matches
5. Countdown number (large red text) when `timer !== null`

---

### Audio Engine

The audio engine is built entirely on the **Web Audio API** — no audio files are loaded.

#### Initialisation (`initAudioEngine`)

```
AudioContext
    ├── createMediaStreamDestination()   → streamDest  (routed into the recording)
    ├── Tick buffer (pre-generated)      → 100ms sine wave at 1100 Hz, decays in ~16ms
    └── Silent oscillator (gain 0.00001) → keeps the audio stream alive during silence
```

#### Keyboard Click Sound (`triggerKeyClick`)

Three synthesised layers fire simultaneously on each character:

| Layer            | Frequencies              | Duration           | Purpose                          |
| ---------------- | ------------------------ | ------------------ | -------------------------------- |
| **Thock** (body) | Bandpass @ 420 Hz, Q=1.2 | 60 ms              | Low-mid punch of key bottom-out  |
| **Tick** (snap)  | High-pass @ 3500 Hz      | 18 ms              | Crisp plastic registration click |
| **Clack** (echo) | Bandpass @ 900 Hz, Q=2.0 | 12 ms, +4 ms delay | Subtle key-up rebound            |

All three layers use white-noise bursts shaped by exponential gain envelopes.

#### Countdown Beep (`triggerTick`)

Pre-generated sine wave at 1100 Hz with a sharp exponential decay (~16 ms). Fires once per countdown second and is routed to both the speaker and the recording stream.

---

### Recording & MP4 Export Pipeline

**1. WebCodecs MP4 Export (`startMp4Export`) — Primary:**

```
buildQuizTimeline(quizData, voiceClips)
        │
        ├── renderOfflineAudioMix() → OfflineAudioContext (48 kHz) → AudioEncoder (AAC)
        └── Frame loop (30 FPS)     → draw(..., timing) → VideoFrame → VideoEncoder (H.264)
                                                                            │
                                                                            ▼
                                                                  Mp4Muxer.Muxer
                                                                            │
                                                                            ▼
                                                      Blob (video/mp4) → Auto-download
```

**2. MediaRecorder Pipeline (`startEngine`) — WebM & Fallback:**

```
canvas.captureStream(30)  →  VideoTrack  ─┐
                                           ├──  MediaStream  →  MediaRecorder
streamDest.stream         →  AudioTrack  ─┘
                                                    │
                                           ondataavailable
                                           (every 100ms chunk)
                                                    │
                                             recordedChunks[]
                                                    │
                                           mediaRecorder.stop()
                                                    │
                                           finalizeExport()
                                                    │
                                  Blob → Object URL → <a>.click() → download
```

**Wake lock:** `navigator.wakeLock.request('screen')` is called during `MediaRecorder` generation and re-acquired on `visibilitychange` events to prevent the screen from sleeping mid-recording.

---

### Data Flow Diagram

```
User pastes quizData
        │
        ▼
   startEngine()
        │
        ├── eval() parses quizData array
        ├── initAudioEngine()  →  AudioContext + streamDest
        ├── canvas.captureStream(30)  →  videoStream
        ├── MediaStream(video + audio tracks)
        ├── MediaRecorder.start(100ms)
        │
        ▼
  startQuizProcess()   [async loop]
        │
        ├── render()  per character / phase
        ├── triggerKeyClick()  per character
        ├── triggerTick()  per countdown tick
        │
        ▼
  mediaRecorder.stop()
        │
        ▼
  finalizeExport()
        │
        ├── Blob  ←  recordedChunks[]
        ├── Object URL
        └── Auto-download
```

---

## 3. Customisation Reference

| What to change          | Where                | Variable / value                              |
| ----------------------- | -------------------- | --------------------------------------------- |
| Typing speed            | `startQuizProcess()` | `await wait(50)` — increase for slower typing |
| Click sound decay       | `triggerKeyClick()`  | `now + 0.03` on the gain ramp                 |
| Click sound volume      | `triggerKeyClick()`  | `thockGain.gain.setValueAtTime(0.35, ...)`    |
| Countdown beep pitch    | `initAudioEngine()`  | `1100` in `Math.sin(2 * Math.PI * 1100 * t)`  |
| Answer highlight colour | `render()`           | `"#10b981"` (Tailwind emerald-500)            |
| Video bitrate           | `startEngine()`      | `videoBitsPerSecond: 8000000`                 |
| Canvas resolution       | HTML                 | `width="1080" height="1920"` on `<canvas>`    |
| Options pause duration  | `startQuizProcess()` | `await wait(1000)` after options render       |
| Answer reveal duration  | `startQuizProcess()` | `await wait(2500)` after answer highlight     |
