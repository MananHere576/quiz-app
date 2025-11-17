# 📱 Quiz App

A simple yet engaging **Flutter Quiz App** built using Dart and Flutter SDK. This app challenges users with multiple-choice questions, tracks their score, and provides immediate feedback — all in a clean, mobile-friendly UI.

---

## 🚀 Features

- Multiple choice questions
- Score tracking
- Immediate feedback after each answer
- Light and dark theme support
- Responsive UI for phones and tablets
- Timer per question

---

## 🛠️ Tech Stack

- **Flutter** (v3.32.1)
- **Dart**
- **Material 3 Design**

---
## 📦 Platforms Supported

- 🌐️ Web (HTML5)
- 💻 Windows
- 📱 Android

---

## 📸 Screenshots

> Screenshots from each platform

### 🖥️ Windows

| Home                                          | Question                                              | Result                                            |
|-----------------------------------------------|-------------------------------------------------------|---------------------------------------------------|
| ![Home](screenshots/windows/windows-home.png) | ![Question](screenshots/windows/windows-question.png) | ![Result](screenshots/windows/windows-result.png) |

### 🌐 Web

| Home                                  | Question                                      | Result                                    |
|---------------------------------------|-----------------------------------------------|-------------------------------------------|
| ![Home](screenshots/web/web-home.png) | ![Question](screenshots/web/web-question.png) | ![Result](screenshots/web/web-result.png) |

### 📱 Android

| Home                                          | Question                                              | Result                                            |
|-----------------------------------------------|-------------------------------------------------------|---------------------------------------------------|
| ![Home](screenshots/android/android-home.png) | ![Question](screenshots/android/android-question.png) | ![Result](screenshots/android/android-result.png) |


---

## 🌐 Live Demo

- 🔗 **Web (GitHub Pages):**  
  [Demo](https://mananhere576.github.io/quiz-app/)

---

## 🚀 Getting Started

### Prerequisites

- Flutter SDK `v3.32.1`
- Dart SDK `v3.8.1`

### Run the app

```bash
# Clone the repo
git clone https://github.com/mananhere576/quiz-app.git
cd quiz-app

# Get packages
flutter pub get

# Run the app (Web)
flutter run -d chrome

# Run the app (Windows)
flutter config --enable-windows-desktop
flutter run -d windows

# Run the app (Android)
flutter run -d android