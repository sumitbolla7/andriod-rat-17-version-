# andriod-rat-17-version-
<p align="center">
  <img src="images/banner.png" width="100%">
</p>

# Android RAT 17

> Android Gradle vulnerability Android version 17+
Andriod gradle vulnerability andriod version 17+ 
# Android RAT 17

> **A modular Android Studio project demonstrating remote device administration concepts for Android development, security education, and authorized testing environments.**

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge\&logo=android\&logoColor=white)
![Java](https://img.shields.io/badge/Language-Java-orange?style=for-the-badge\&logo=openjdk\&logoColor=white)
![Android Studio](https://img.shields.io/badge/IDE-Android%20Studio-3DDC84?style=for-the-badge\&logo=androidstudio\&logoColor=white)
![Gradle](https://img.shields.io/badge/Build-Gradle-02303A?style=for-the-badge\&logo=gradle)
![Telegram](https://img.shields.io/badge/API-Telegram-26A5E4?style=for-the-badge\&logo=telegram)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

---

# Overview

**Android RAT 17** is an Android Studio sample project designed to demonstrate modular application architecture, foreground services, Telegram Bot integration, and Android component communication. The project is intended for Android developers, students, and security researchers who are learning Android application development within controlled and authorized environments.

---

# Highlights

* Modular Java architecture
* Telegram Bot API integration
* Background and foreground service implementation
* Auto-start support
* Runtime permission handling
* Device information collection
* Camera integration
* Audio recording support
* GPS location retrieval
* Contact management
* SMS access
* File browser implementation
* Gallery media access

---

# Feature List

| Feature            | Description                                      |
| ------------------ | ------------------------------------------------ |
| Device Information | Display hardware and software details            |
| Location           | Obtain current GPS coordinates                   |
| Camera             | Capture images using front or rear camera        |
| Audio Recorder     | Record microphone audio for a specified duration |
| Contacts           | Read stored contacts                             |
| SMS                | Read text messages                               |
| Gallery Browser    | Access recent gallery media                      |
| File Manager       | Browse device storage                            |
| Background Service | Keep services running in the background          |
| Foreground Service | Persistent foreground execution                  |
| Auto Start         | Launch service after device reboot               |

---

# Project Requirements

* Android Studio (Latest Version Recommended)
* Java
* Android SDK
* Gradle
* Telegram Bot Token
* Telegram Chat ID

---

# Getting Started

Clone the repository:

```bash
git clone https://github.com/yourusername/android-rat-17.git
```

Open the project in Android Studio.

Allow Gradle to complete synchronization.

Configure your Telegram Bot credentials.

Build and install the application on an authorized Android device.

---

# Configuration

Create or update the configuration values:

```properties
BOT_TOKEN=YOUR_TELEGRAM_BOT_TOKEN
CHAT_ID=YOUR_TELEGRAM_CHAT_ID
```

---

# Supported Commands

| Command     | Function                                |
| ----------- | --------------------------------------- |
| `/alive`    | Check whether the application is online |
| `/help`     | Display available commands              |
| `/status`   | Retrieve device information             |
| `/location` | Get current GPS location                |
| `/camera`   | Capture an image with the rear camera   |
| `/frontcam` | Capture an image with the front camera  |
| `/audio20`  | Record microphone audio for 20 seconds  |
| `/contacts` | Read contact list                       |
| `/sms`      | Read SMS messages                       |
| `/files`    | Browse gallery media                    |
| `/filemn`   | Open file manager                       |

---

# Building

Generate a debug APK:

```
Build → Build APK(s)
```

Generate a signed release APK:

```
Build → Generate Signed Bundle / APK
```

---

# Technology Stack

* Java
* Android SDK
* Android Studio
* Gradle
* Telegram Bot API

---

# Project Structure

```
app/
 ├── activities/
 ├── services/
 ├── commands/
 ├── receivers/
 ├── utils/
 ├── helpers/
 └── resources/
```

---

# Permissions

Depending on the enabled modules, the application may request permissions such as:

* Camera
* Microphone
* Location
* Contacts
* SMS
* Storage
* Notifications
* Foreground Service

---

# License

This project is released under the **MIT License**.

---

# Disclaimer

This repository is provided strictly for Android development learning, software architecture study, and defensive security research. It should only be used with devices and environments where you have explicit authorization. Users are responsible for ensuring compliance with all applicable laws, organizational policies, and platform requirements.
