# Digital Wardrobe Android App

An Android application for digitizing your wardrobe and virtually trying on different clothing combinations using Computer Vision and AI.

## Project Setup

This project is built with:
- **Language:** Kotlin
- **Min SDK:** API 26 (Android 8.0)
- **Target SDK:** API 34 (Android 14)
- **Java Version:** 17
- **Build Tool:** Gradle 8.2

## Building the Project

1. Make sure you have Java 17 installed
2. Open the project in Android Studio, or use the Gradle wrapper:
   ```bash
   ./gradlew build
   ```

The Gradle wrapper will automatically download the required Gradle distribution on first run.

## Project Structure

```
DigitalWardrobe_v2/
├── app/
│   ├── build.gradle          # App module build configuration
│   ├── src/
│   │   └── main/
│   │       ├── AndroidManifest.xml
│   │       ├── java/com/digitalwardrobe/app/
│   │       │   └── MainActivity.kt
│   │       └── res/          # Resources (layouts, strings, colors, etc.)
│   └── proguard-rules.pro
├── build.gradle              # Project-level build configuration
├── settings.gradle           # Project settings
└── gradle.properties         # Gradle properties

```

## Requirements

- Java 17 or higher
- Android SDK (API 26+)
- Android Studio (recommended) or command line build tools

## Status

Currently implementing Phase 1: Setup & Authentication
- ✅ Task 1.1: Project Setup - Android project created with Kotlin, Gradle configured, min SDK 26+

