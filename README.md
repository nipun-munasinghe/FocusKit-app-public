# FocusKit

**Offline-first productivity, focus timer, task planning, hydration tracking, and daily routine app for Android.**

🌐 **Website & Download Page:** [nipun-munasinghe.github.io/FocusKit-app-public](https://nipun-munasinghe.github.io/FocusKit-app-public/)  
📦 **Latest APK Download:** [Download focuskit.apk](https://github.com/nipun-munasinghe/focuskit-app-public/releases/latest/download/focuskit.apk)  
🏷️ **All Releases:** [GitHub Releases](https://github.com/nipun-munasinghe/focuskit-app-public/releases)

![FocusKit main screens: Today, Tasks, Focus, Insights, and Settings](./assets/all-main-screens.jpeg)

---

## About FocusKit

FocusKit is a mobile-first, **100% offline-first** productivity toolkit for Android. All tasks, focus sessions, hydration logs, scenarios, routines, templates, reminders, custom sounds, and personalization preferences live locally on your device in `AsyncStorage`—**no account, backend, or cloud sync required**.

---

## Features

- **Today Dashboard**
  - Time-of-day greeting, quick actions (**+ Add Task**, **Start Focus**, **💧 Water** toggle), and dual progress bars for **Today's Tasks** & **Daily Focus Goal**
  - Live **Active Focus Session** & **Active Parallel Reminders** banners and **Today Scenario** card
  - Scannable **Overdue**, **Upcoming Today**, **Completed Today**, and **Quick Notes & Anytime** sections
- **Dedicated Water Reminder & Hydration Tracker**
  - 1-tap On/Off switch, `+ Cup` logging, `Undo`, Pause/Resume/Stop, next-sip countdown, and daily hydration progress bar
  - Custom `MM:SS` reminder intervals (5s minimum), **Manual / Scheduled / Both** modes, customizable daily `ml` goal & cup size with optional auto-stop
  - Interactive Android notification actions (**Got a Sip ✓**, **Skipped**, **Stop**) that log hydration in the background and dismiss the notification
- **Tasks Management & ⚡ Quick Capture**
  - Filter by **By Date** (`Yesterday`, `Today`, `Tomorrow`, monthly calendar), **Notes & Anytime**, or **All Tasks**, plus status and priority filters
  - Supports Notes, Checklist Subtasks, repeatable weekday Task Reminders, built-in `HH:MM:SS` task countdown timers, and custom categories
  - **⚡ Quick Capture** floating action button with one-line smart date/time/duration parsing, plus **Task Templates** and **Recurring Routines**
- **Focus Timer, Ambient Audio & Parallel Reminders**
  - `25/5 Classic Pomodoro`, `50/10 Deep Work`, and savable `Custom` (`HH:MM:SS`) presets linked to Today's tasks or Free Focus
  - Persistent countdown across reloads, **Persistent Mini Timer** bar, Break confirmation sheets, **Rain & Nature** ambient audio, and optional Do Not Disturb mode
  - **Parallel Reminders** (*Short Break*, *Stretch*, or custom rules) with custom emoji, HSL colors, `HH:MM:SS` intervals, custom device audio files, and vibration patterns
- **Daily Scenarios**
  - Reusable routine templates combining **Tasks**, bounded **Parallel Reminders**, **Focus Blocks**, and automatic **Water Reminder** triggers
  - Supports Manual or Scheduled (`daysOfWeek` + time window) activation, immutable run snapshots, duplicate, archive, pause/resume, and end early
- **Insights & Weekly Review**
  - Daily focus minutes, completed tasks, **Current Streak**, **Best Study Day**, 7-day planned vs. completed review, and interactive **Burnup** & **Burndown** charts
- **Android Native Integration & Personalization**
  - **FocusKit Quick Actions** home-screen widget, launcher long-press shortcuts (*Today's Progress*, *Start 25/5 Focus*, *Add Task*), and 6 dedicated Android notification channels
  - **System / Dark / Light** themes, **Glassmorphism** (*Subtle*, *Balanced*, *Frosted*) or Solid UI, collapsible **HSL Color Picker**, and full **JSON Backup & Restore**

---

## Android Installation Guide

1. **Download the APK** from the [FocusKit website](https://nipun-munasinghe.github.io/FocusKit-app-public/) or directly via [focuskit.apk](https://github.com/nipun-munasinghe/focuskit-app-public/releases/latest/download/focuskit.apk).
2. **Allow "Install unknown apps"** for your browser or file manager when prompted by Android.
3. **Grant Notification Permission** on first launch for Focus, Task, Water, and Scenario alerts.
4. **Exclude FocusKit from Battery Optimization** *(Recommended)*: On Xiaomi, Samsung, OnePlus, or strict Android Doze settings, set FocusKit's battery usage to **Unrestricted** so scheduled hydration, focus, and scenario notifications fire reliably on time.

> **Compatibility:** The release APK targets modern 64-bit ARM Android devices (`arm64-v8a`).

---

## License

MIT License — see [LICENSE](./LICENSE) for details.
