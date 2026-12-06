<p align="center">
  <img src="assets/ic_mindora_foreground_1796556244773.jpg" alt="MINDORA Logo" width="104" />
</p>

<h1 align="center">MINDORA</h1>

<h3 align="center">FOCUS YOUR POTENTIAL</h3>

<p align="center">
  <b>Your Study. Your Goals. Your Progress.</b>
</p>

<p align="center">
  A modern, offline-first Android study management, exam countdown, focus timer and productivity companion built with Kotlin and Jetpack Compose.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Price-100%25%20Free-10B981?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Version-1.0.0-2563EB?style=for-the-badge" />
</p>

---

<p align="center">
  <img src="assets/img_mindora_hero_1796556245438.jpg" alt="MINDORA Visual Banner" width="760" />
</p>

<p align="center">
  <a href="https://github.com/zahidhx/MINDORA-DOWNLOAD/releases/latest">
    <img src="https://img.shields.io/badge/⬇%20DOWNLOAD-LATEST%20APK-10B981?style=for-the-badge" />
  </a>
</p>

<p align="center">
  <b>100% Free · Made for Students · Focus on Your Goals</b>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Core Features](#core-features)
- [App Screenshots](#app-screenshots)
- [Installation Guide](#installation-guide)
  - [Step-by-Step Installation](#step-by-step-installation)
  - [Recommended Permissions on Android](#recommended-permissions-on-android)
  - [Adding Home Screen Widgets](#adding-home-screen-widgets)
- [Updates](#updates)
- [Privacy & Security](#privacy--security)
- [Tech Stack](#tech-stack)
- [Support MINDORA](#support-mindora)
- [Developer](#developer)
- [Version Information](#version-information)

---

## Overview

**MINDORA** (*Focus Your Potential*) is designed for students, admission candidates, and focused learners who want an all-in-one study workspace that works reliably offline. It combines live exam countdowns, native Jetpack Glance home screen widgets, Pomodoro and precision stopwatch timers, a multi-horizon study planner, spaced repetition tracking, and a native `AlarmManager` alarm system with custom audio playback and snooze support.

> *"Your potential deserves your focus."*

---

## Core Features

| Module | Capabilities |
|:--|:--|
| **🎯 Smart Dashboard** | Personalized greeting, live clock & date, upcoming exam cards, daily study target progress ring, daily streak & total hours, motivational Bengali/English quotes, and quick-launch shortcuts. |
| **⏳ Universal Event Countdown** | Unlimited custom events with editable date, exact time, timezone (`Asia/Dhaka` + selectable timezones), category, color, pause/hide, soft-delete/restore, and detail view. Preloaded with **RU Admission Exam** & **GST Admission Exam** (fully editable). |
| **📱 Native Home Screen Widgets** | 4 resizable **Jetpack Glance** widgets (**Universal Event**, **RU**, **GST**, and **Motivational Quote**) in Small, Medium, and Large sizes with customizable Light, Dark, Red, Blue, and Gold themes. |
| **🍅 Focus Timer & Stopwatch** | Pomodoro presets (`25/5`, `50/10`, `90/15`) + custom durations, full-screen focus mode, completion sound/vibration, and background-accurate millisecond stopwatch with lap history & session logging. |
| **📅 Study Planner & Calendar** | Daily, weekly, and monthly plans with subject tags, priorities, deadlines, completion tracking, and a monthly calendar dot overview. |
| **🔔 Native Alarm System** | Multi-alarm support powered by `AlarmManager`, foreground audio service (`AlarmPlayerService`), full-screen Stop/Snooze alert (`AlarmRingActivity`), custom device audio picker, daily repeat, and boot-time recovery. |
| **📈 Analytics & Revision** | Subject-wise study hours, streak heatmaps, manual session logging, spaced repetition rounds with confidence levels, exam checklist, and custom quick notes. |
| **🎨 Theme & Data Control** | **Light**, **Dark**, and **System Default** themes, **24-hour / 12-hour** toggle, **CSV** study history export, and full **JSON** backup & restore. |

---

## App Screenshots

Explore the MINDORA experience.

<table align="center">
  <tr>
    <td align="center" width="33%">
      <img src="assets/screensot1.jpg" alt="Smart Dashboard" width="100%" />
      <br /><b>🎯 Smart Dashboard</b>
      <br /><sub>Live clock, streak & daily target</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screensot2.jpg" alt="Event Countdowns" width="100%" />
      <br /><b>⏳ Event Countdowns</b>
      <br /><sub>Unlimited exams & deadlines</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screensot3.jpg" alt="Focus Timer" width="100%" />
      <br /><b>🍅 Focus Timer</b>
      <br /><sub>Pomodoro presets & subjects</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screensot4.jpg" alt="Study Planner" width="100%" />
      <br /><b>📅 Study Planner</b>
      <br /><sub>Daily, weekly & monthly targets</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screensot5.jpg" alt="Tools & Hub" width="100%" />
      <br /><b>🧰 Tools & Hub</b>
      <br /><sub>Analytics, alarms, revision & notes</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screensot6.jpg" alt="Quick Access and Daily Motivation" width="100%" />
      <br /><b>✨ Quick Access & Motivation</b>
      <br /><sub>Shortcuts, daily quotes & priority tasks</sub>
    </td>
  </tr>
</table>

---

## Installation Guide

### Step-by-Step Installation

1. Visit the official [MINDORA Releases page](https://github.com/zahidhx/MINDORA-DOWNLOAD/releases/latest).
2. Download the latest `.apk` file from the release assets.
3. Open the downloaded APK file.
4. If Android asks, allow **Install unknown apps** from that source.
5. Tap **Install**.
6. Open MINDORA and start organizing your goals!

> **Important:** Only download MINDORA from this official repository. Android or Google Play Protect may show a security warning when installing apps outside Google Play. If prompted, select **More details → Install anyway**.

### Recommended Permissions on Android

For alarms, timers, and widgets to work reliably, allow the following when prompted:

| Permission | Why it is needed |
|:--|:--|
| **Notifications** | Exam reminders, focus timer and alarm alerts |
| **Alarms & Reminders** | Exact-time alarms and countdown reminders |
| **Battery: Unrestricted** | Keeps timers and alarms accurate in the background |
| **Autostart** *(some devices)* | Restores alarms after device reboot |

### Adding Home Screen Widgets

1. Long-press an empty area on your home screen.
2. Tap **Widgets** and search for **MINDORA**.
3. Choose a widget (Universal Event, RU, GST, or Motivational Quote).
4. Drag it to your home screen and resize as you like.

---

## Updates

New MINDORA versions will be published through **GitHub Releases**.

[**⬇ Download Latest MINDORA APK**](https://github.com/zahidhx/MINDORA-DOWNLOAD/releases/latest)

When a new version is released, download and install it to update your app. Existing app data should be preserved when the new APK is signed with the same signing key and installed as a compatible update.

---

## Privacy & Security

Your privacy matters.

MINDORA is designed with an **offline-first** and privacy-conscious approach. For complete details about data handling, app permissions, and third-party services, please read the **Privacy Policy** available inside the application.

---

## Tech Stack

| Layer | Technology |
|:--|:--|
| **Language** | Kotlin |
| **UI** | Jetpack Compose |
| **Widgets** | Jetpack Glance |
| **Alarms** | Android `AlarmManager` + Foreground Service |
| **Data** | Offline-first local storage, CSV export, JSON backup & restore |

---

## Support MINDORA

MINDORA is free to use. If you enjoy the app and want to support its continued development, you can voluntarily support the developer. Every contribution is appreciated and helps support future improvements.

<div align="center">
  <a href="https://www.supportkori.com/zahidhx">
    <img src="https://img.shields.io/badge/❤️_SUPPORT_MINDORA-10B981?style=for-the-badge" />
  </a>
</div>

---

## Developer

<div align="center">

Developed with ❤️ by **Zahid Hasan**

<a href="https://github.com/zahidhx">
  <img src="https://img.shields.io/badge/GitHub-zahidhx-181717?style=for-the-badge&logo=github" />
</a>
<a href="https://wa.me/zahid_hx">
  <img src="https://img.shields.io/badge/WhatsApp-Contact%20Developer-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" />
</a>

</div>

---

## Version Information

| Information | Details |
|:--|:--|
| **App Name** | MINDORA |
| **Current Version** | v1.0.0 |
| **Platform** | Android |
| **Technology** | Kotlin, Jetpack Compose |
| **Pricing** | Free |
| **Distribution** | GitHub Releases |

---

<div align="center">

⭐ **If you enjoy MINDORA, share it with your friends!**

**MINDORA — FOCUS YOUR POTENTIAL** ❤️

<sub>Made with dedication for students and focused learners.</sub>

</div>
