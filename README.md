# Warp Core (by MONOC)

A phone-only, offline workout logger with a starship-console look. The app ships **empty**: it runs whatever training program you load from a private program file. Programs, progress and logs stay on the device.

Application created by S. Scott Larsen · MONOC Engineering

## Features

- **Home:** a landing page with who's signed in, a theme picture, your programs (Continue resumes an active workout, otherwise starts today's), New program (Upload works now; Build and Browse are marked Soon), All logs and Settings. Tabs stay hidden until you open a program.
- **Themes:** MONOC (default) and Starship, chosen in Settings → Appearance. Each theme has its own words for the main actions. Your choice is kept until you change it or reset settings.
- **Command:** a status ring for weeks and days (complete, in progress, on duty, missed, scheduled), plus the selected day's targets and Engage.
- **Training:** a timeline session view with a pace clock (start/pause), one-tap set logging, 5-lb weight dial, rep steppers, and inline cardio burst timers. Timed sets, carries, intervals and timed stretches have a **▶** button that opens a timer sheet (5-second get ready, per-side switching, auto-log when done); bursts use the same sheet. Optional voice control (Android Chrome first): while a timer sheet is up, say Commence, All stop, Proceed or Reset; a Voice switch sits on the workout screen. Warm-up and cool-down moves each have an **i** button that opens a Brief.
- **Logs:** per-exercise history with progress charts.
- **Engineering:** import and export for the **program**, the **logs**, or **everything**. Log imports merge and ask before overwriting anything. Every export can be saved as a file or copied as text.
- Works fully offline after the first load (service worker). Data lives in localStorage with an IndexedDB mirror.
- **Quick workouts (off-plan):** sauna + cold plunge rounds (default 15/4, 15/3, 15/2, all adjustable, waits for Commence or auto-advances), cardio sessions (any activity, stopwatch or timer with overtime, distance, optional core finisher, voice "End session") and quick strength (start empty, from a routine, repeat last, or any program day; bursts, warm-up and core finisher toggles; save as routine). They go to Logs → Cardio · Quick and never move your plan.
- **Program builder:** 8 templates (Rising Reps Cycle, HIIT Intervals, Shred, Weight Loss, Station Circuit, Strength Foundation, Push/Pull/Legs, Blank) with switches for bursts, last-set technique, deload, daily core and warm-up; spreadsheet import/export (.xlsx and .csv template); copy a program; exercise library with your own moves. Create with AI: describe your goals, copy a ready-made prompt into Claude, paste the reply back and the program loads.
- **Themes:** MONOC Light (default), MONOC Dark, Volt and Starship. Light, Dark and Volt share one layout; each theme has its own sounds (Chime, Pulse, Signal), changeable in Settings.
- **My programs:** keep several programs and switch between them from Home; progress on each is kept.

## Install on iPhone

1. Serve this folder over HTTPS (for example, GitHub Pages from `main`).
2. Open the URL in **Safari** → **Share** → **Add to Home Screen**.
3. Open it once from the icon while online. After that it runs offline.
4. In the app, tap **Load training file** and choose your program file.

## Program files

Program files (`*.program.json`) are **not** stored in this repo. A program file is JSON with:

| Field | Meaning |
|---|---|
| `format` | always `"monarch-program"` |
| `id`, `name`, `subtitle` | identity; progress is tracked per `id` |
| `weeks`, `sessionMinutes` | program length and the session time budget |
| `cycles[]` | `{key, name, weeks:[start,end], deloadLast}` |
| `tiers`, `tierStep` | rep ranges per week-in-cycle for each exercise kind (last entry = recovery week) |
| `weekNotes`, `techniques`, `safetyRule` | banner text per week-in-cycle |
| `days[]` | `{code, name, armDay, warmup:[...]}` |
| `plan` | per cycle key: one `{core:[ids], add:[ids]}` per day |
| `exercises` | `id → {name, kind, load, sets, start, inc, fixed, unit, cue, how:[steps]}` |
| `burstMoves`, `standingOrders`, `sickbay` | optional text lists |

Logs are keyed by exercise `id`, so history and suggested weights carry across programs that reuse the same ids.

## Updating

Edit the files, bump `VERSION` in `sw.js`, then push. Data on the phone is not affected.
