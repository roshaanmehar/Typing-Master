# Typing Speed Master — Design Spec

**Date:** 2026-07-20
**Status:** Draft for approval
**Author:** design session (user + Claude)

## 1. Purpose

A personal "quantified self" typing-analytics tool for Windows. It runs quietly in the
background, monitors the user's own typing across all applications, and surfaces insights
inspired by Monkeytype: typing speed over time, volume (keys/words), a correction-rate
error proxy, and true accuracy via a built-in typing test. Analytics are segregated by
**physical keyboard** (laptop built-in vs each external keyboard) and by **language**
(English vs Roman Urdu).

This is an honest self-monitoring tool used on the user's own machine: visible tray icon,
no stealth, no concealment features.

## 2. Key decisions (locked)

| Decision | Choice |
|---|---|
| App model | **Hybrid**: passive background monitoring + Monkeytype-style typing test for true accuracy |
| Keyboard-source detection | **Core feature** — segregate all analytics per physical device (Raw Input API) |
| Data storage | **Metrics only** — raw text never persisted; words analyzed in-memory, only counts/timings stored |
| IDE | Visual Studio 2022 Community |
| Frontend | **Blazor Hybrid** (WebView2) desktop app, launched on demand |
| Language detection | English word-list membership is the primary signal; non-English plausible words → Roman Urdu; gibberish → "unknown" bucket |
| Punctuation | Treated as word separators, never counted as errors |

## 3. Why NOT the obvious alternatives

- **True passive "accuracy" is impossible.** Background monitoring has no target text, so it
  cannot know intent ("teh" vs "the"). Passive signals: speed, volume, correction rate.
  True accuracy comes only from the built-in test mode with known target text.
- **Not a Windows Service.** Services run in session 0 and cannot observe the interactive
  user's keystrokes. A user-session **tray app** is required for capture to work.
- **Not a single process.** Splitting the always-on Agent from the on-demand Dashboard keeps
  the resident memory footprint tiny (the UI framework is only in memory while viewing stats).

## 4. Architecture — two processes + shared data library

```
TypingMonitor.Agent  (always on, lean)      TypingMonitor.Dashboard (on demand)
  - system tray icon (NotifyIcon)             - Blazor Hybrid (WinForms/WPF host + WebView2)
  - Raw Input keyboard capture                - Monkeytype-style dark UI
  - analytics pipeline + language ID          - graphs over time (per device / language)
  - writes 1-min metric buckets to SQLite     - typing-test mode (true WPM + accuracy)
        \                                    /
         \-----> SQLite file (metrics only) <-----/
                 shared via TypingMonitor.Data
```

- **TypingMonitor.Data** — class library: SQLite access (Microsoft.Data.Sqlite), schema
  migrations, repository types, shared DTOs. Referenced by both apps.
- **TypingMonitor.Agent** — background tray app. Uses `Microsoft.Extensions.Hosting`
  generic host. Owns a message-only window for Raw Input, the analytics pipeline, and the
  periodic DB writer. No UI framework beyond the tray icon.
- **TypingMonitor.Dashboard** — Blazor Hybrid app. Reads DB, renders analytics + hosts the
  typing test. Launched from the tray menu; not resident.

## 5. Component detail

### 5.1 Keyboard capture (Agent)
- **Raw Input API** (`RegisterRawInputDevices` + `WM_INPUT`), the only API that tags each
  keystroke with a device handle (`hDevice`) — this is what enables per-keyboard analytics.
- Registered with `RIDEV_INPUTSINK` so keystrokes are captured even when unfocused.
- Requires a hidden **message-only window** (`HWND_MESSAGE`) to receive `WM_INPUT`.
- **Device classification:** `GetRawInputDeviceInfo` → device path. Built-in laptop keyboards
  enumerate as PS/2/ACPI; USB/Bluetooth keyboards carry `VID_/PID_`. Map device path → row in
  `devices` table with a user-editable friendly name and a kind (`laptop` | `external`).
- VKey → character via `ToUnicodeEx` using the foreground layout; modifier state tracked.

### 5.2 Analytics engine (Agent)
Consumes `(deviceId, vkey, char, isDown, timestamp)` events:
- **Word segmentation:** accumulate chars; boundary = space/enter/tab. Punctuation stripped
  and treated as a separator, **never** an error.
- **WPM:** `(chars / 5) / minutes`, rolling, with idle-gap pausing (gaps > N seconds don't
  count as typing time). Also raw WPM.
- **Correction rate:** backspace/delete count relative to chars → passive error proxy.
- **Language ID:** on each finished word, classify in-memory (see 5.4).
- **Roll-up:** aggregate into fixed **1-minute buckets** keyed by (device, language). Keeps
  DB small and over-time graphs cheap. Flushed periodically.

### 5.3 Test mode (Dashboard)
Focused typing screen with known target text → **true** WPM, **true** accuracy, consistency,
duration. Stored in `test_results`, separate from passive stats, for benchmarking.

### 5.4 Language detection: English vs Roman Urdu
- Bundle an English word list (~100k words) as an embedded resource → in-memory `HashSet`
  for O(1) lookups.
- Finished word (lowercased, punctuation stripped):
  - in English list → **English**
  - not in English list, but plausible (length/char heuristics, optional small Roman-Urdu
    n-gram/word list) → **Roman Urdu**
  - otherwise → **unknown** (not counted; guard against gibberish). Toggle available.
- Only per-language **counts** are stored, never the words themselves.

## 6. Data model (SQLite, metrics only)

- `devices(id, device_path UNIQUE, friendly_name, kind, first_seen)`
- `interval_stats(id, device_id, bucket_ts, lang, keystrokes, chars, words,
  backspaces, active_ms, sum_word_len)` — one row per (minute-bucket, device, language)
- `sessions(id, device_id, start_ts, end_ts)` — optional typing-burst grouping
- `test_results(id, device_id, ts, target_len, wpm, raw_wpm, accuracy, consistency,
  duration_ms, lang)`

No table stores raw typed text.

## 7. RAM strategy
- Only the Agent is resident. Target a small working set: minimal dependencies, no UI
  framework, `HashSet`-based language lookup, batched DB writes.
- Publish the Agent trimmed (and evaluate NativeAOT) to reduce footprint. Dashboard is
  on-demand, so its heavier footprint is not always paid.

## 8. Auto-start
Registered via **Task Scheduler** (logon trigger) for the Agent. Chosen over the registry
Run key so it can start reliably at user logon.

## 9. Build order (phased)
0. Solution + 3 projects (Agent, Dashboard, Data) + SQLite schema/migrations.
1. Raw Input capture + device identification + tray icon. **Prove capture + device split.**
2. Analytics engine: WPM, word counts, correction rate, punctuation handling.
3. Language detection (English dictionary primary; Roman Urdu / unknown buckets).
4. Dashboard: over-time graphs + per-device and per-language filters (Monkeytype aesthetic).
5. Typing-test mode with true accuracy.
6. Auto-start at login + RAM-trimming publish profile.

## 10. Out of scope (for now)
- Cloud sync / multi-machine aggregation.
- Non-Windows platforms.
- Storing raw keystroke text or word-frequency tables.
- Languages beyond English and Roman Urdu.
```