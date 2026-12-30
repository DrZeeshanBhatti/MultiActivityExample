# MultiActivityExample

Developed by Dr. Zeeshan Bhatti

## Overview
`MultiActivityExample` (package: `com.myweb.multiactivityexample`) is a starter Android Studio Java project prepared for demonstrating multi-activity navigation.

## Learning Objectives
- Understanding the standard Android Studio Java project template.
- Setting up Edge-to-Edge display with `WindowInsetsCompat`.

## Technologies Used
- **Language:** Java (Java 11)
- **UI & Layouts:** XML, `ConstraintLayout`
- **AndroidX Libraries:** `appcompat` (1.7.1), `activity` (1.11.0), `constraintlayout` (2.2.1)
- **Design:** Material Components (`com.google.android.material:material` 1.13.0)
- **Build System:** Gradle 8.13 (Kotlin DSL) with Android Gradle Plugin 8.11.2
- **Testing Dependencies:** JUnit 4, AndroidX JUnit, Espresso

## Project Features
- Single-activity starter template (`MainActivity.java`) with `activity_main.xml` (text elements: `Hello World!`).
- Additional activities and `Intent` navigation are not yet implemented.

## Project Structure
```text
MultiActivityExample/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/myweb/multiactivityexample/MainActivity.java
│       └── res/layout/activity_main.xml
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Requirements
- **Android Studio:** Compatible with AGP 8.11.2 (exact version Not specified in project files)
- **JDK:** Java 11
- **Gradle:** 8.13 (configured via Gradle Wrapper)
- **Android SDK:** `minSdk 24`, `compileSdk 36`, `targetSdk 36`

## How to Run
1. Clone or download this repository.
2. Open **Android Studio** and select **Open**.
3. Choose the `MultiActivityExample` folder.
4. Wait for Gradle Sync to finish and run on an emulator or device (API 24+).

## Educational Purpose
This project is a starter educational example for teaching Android activities and navigation.

## Author
Dr. Zeeshan Bhatti

GitHub:
https://github.com/DrZeeshanBhatti
