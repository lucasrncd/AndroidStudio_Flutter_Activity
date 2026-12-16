# 📱 Basic Mobile Application (Flutter)

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)
![Android SDK](https://img.shields.io/badge/Android_SDK_&_ADB-34A853?style=for-the-badge&logo=android&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)

A cross-platform Android mobile application built with **Flutter** and **Dart** in **Android Studio**, engineered, debugged, and compiled into a standalone release APK verified directly on physical Android hardware (**Xiaomi Redmi 6**).

---

## 🚀 Overview

Emulated mobile environments often introduce hardware overhead and inaccurate performance metrics. This project focuses on full end-to-end Android mobile development—implementing clean Flutter UI widgets and core Dart application logic while configuring the underlying **Android SDK, Gradle build pipeline, and Android Debug Bridge (ADB)** for direct USB physical-device debugging and standalone `.apk` deployment.

---

## ✨ Key Features & Engineering Highlights

- **Cross-Platform UI & Core Logic:** Built responsive Flutter widget trees and structured Dart application state inside Android Studio.
- **Physical Hardware Debugging (ADB):** Configured USB debugging, device drivers, and **Android Debug Bridge (ADB)** connections to run live hot-reload testing directly on a **Redmi 6** handset.
- **Build Toolchain & Gradle Resolution:** Resolved Android SDK dependency conflicts and Gradle compilation configurations to generate a stable, installable `.apk` package.
- **Zero-Crash Hardware Verification:** Executed functional end-to-end testing on physical Android hardware to ensure reliable performance and zero runtime crashes.

---

## 🛠️ Tech Stack

- **Framework & Language:** Flutter, Dart
- **IDE & Build Tools:** Android Studio, Android SDK, Gradle
- **Device Testing & Deployment:** Android Debug Bridge (ADB), Physical Android Hardware (Redmi 6)

---

## 📂 Project Structure

```text
flutter_proj/
├── android/              # Native Android project wrapper & Gradle build configs
├── lib/
│   └── main.dart         # Core Flutter UI components and Dart application logic
├── test/                 # Widget and unit test files
├── pubspec.yaml          # Flutter dependencies and asset configuration
└── README.md             # Project documentation
