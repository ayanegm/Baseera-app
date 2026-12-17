# Baseera

**Baseera** is an assistive mobile application that helps visually impaired users navigate and understand their surroundings through real-time audio descriptions, text reading (OCR), and translation.

---

## Features

- **Real-Time Scene Description:** Captures live camera frames and delivers spoken audio descriptions of the user's surroundings.
- **Text Reading (OCR):** Extracts printed text on-device using Google ML Kit for fast, reliable reading.
- **English-to-Arabic Translation:** Translates recognized text on-device to make content accessible in Arabic.
- **Spoken Feedback (TTS):** Reads out scene descriptions and translated text using `flutter_tts`.
- **Backend Inference:** Includes a Python FastAPI backend powered by local Vision-Language Models (`SmolVLM2-500M-Video-Instruct` and `llama.cpp`) for vision-to-text inference.
- **CI/CD Builds:** Automated GitHub Actions workflows for building Android APKs and iOS IPAs.

---

## Tech Stack

- **Mobile App:** Flutter & Dart
- **On-Device ML & Speech:** Google ML Kit (OCR & Translation), `flutter_tts`
- **Backend:** Python, FastAPI, Vision-Language Models (`SmolVLM2-500M-Video-Instruct`, `llama.cpp`)
- **Automation:** GitHub Actions (Android & iOS builds)

---

## Project Structure

```text
Baseera-app/
├── .github/workflows/   # CI/CD workflows for Android & iOS builds
├── android/             # Android platform configuration
├── ios/                 # iOS platform configuration
├── lib/                 # Flutter application source code
├── backend/             # FastAPI server & Vision-Language Model inference
├── linux/
├── macos/
├── web/
└── windows/
```

---

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- Python 3.10+ (for running the backend locally)
- Android Studio / Xcode (for building and running on mobile devices)

### 1. Run the Backend

```bash
cd backend
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --reload
```

*(Update `main:app` to match your actual FastAPI entry file inside `backend/` if different.)*

### 2. Run the Flutter App

```bash
flutter pub get
flutter run
```

Make sure to update the API base URL in the app to point to your running backend instance when testing on a physical device.

---

## CI/CD

GitHub Actions workflows are configured under `.github/workflows/` to automatically build mobile artifacts for Android and iOS.

---

## Author

- **Aya Shawky** — [@ayanegm](https://github.com/ayanegm)
