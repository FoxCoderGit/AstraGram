<p align="center"><img src="assets/banner.svg" alt="AstraGram banner" width="100%"></p>


<p align="center">🌐 <a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a></p>


<h1 align="center">AstraGram</h1>


<p align="center"><strong>Unofficial Telegram client for Android with Python plugins, yt-dlp video downloads and signed in-app updates.</strong></p>


<p align="center">
  <img src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&labelColor=1a1b27" alt="Platform: Android">
  <img src="https://img.shields.io/badge/language-Java%20%2B%20Python-ED8B00?style=flat-square&labelColor=1a1b27" alt="Language: Java + Python">
  <a href="https://github.com/FoxCoderGit/AstraGram/releases/latest"><img src="https://img.shields.io/github/v/release/FoxCoderGit/AstraGram?style=flat-square&labelColor=1a1b27&color=2ea043" alt="Latest release"></a>
  <a href="https://github.com/FoxCoderGit/AstraGram/stargazers"><img src="https://img.shields.io/github/stars/FoxCoderGit/AstraGram?style=flat-square&labelColor=1a1b27&color=e3b341" alt="GitHub stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--2.0-blue?style=flat-square&labelColor=1a1b27" alt="License: GPL-2.0"></a>
</p>


<p align="center">
  <a href="https://github.com/FoxCoderGit/AstraGram/releases/latest"><strong>Download</strong></a> ·
  <a href="FEATURES.md">Features</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/FoxCoderGit/AstraGram/issues">Issues</a> ·
  <a href="SECURITY.md">Security policy</a>
</p>


> **AstraGram** is an independent Android client based on the Telegram for Android source code. It keeps the familiar Telegram experience and adds optional tools for media, automation and project services.
>
> AstraGram is not affiliated with Telegram, Yandex or exteraGram. Their names and services belong to their respective owners.


## ✨ Highlights


| Feature | Description |
| --- | --- |
| 🐍 **Python plugins** | Manage optional built-in features and install Python plugins or compatible Elyx archives from files, including attachments in chats and channels. Some exteraGram SDK APIs and Elyx package features are still unavailable. |
| 🎬 **Video link download** | Optional yt-dlp integration with FFmpeg conversion. A supported public link can be queued as a video and sent after download completes. |
| 🔄 **Signed in-app updates** | Background update checks, `versionCode` comparison, release notes, retry/resume support and APK SHA-256/signature validation before installation. |
| 🎵 **Yandex Music** | Optional search, favourites and audio sending. Each user signs in with their own Yandex account or token; AstraGram does not ship a shared music account. |
| 📥 **Background media tasks** | Queued downloads and uploads continue outside the current chat and are visible in the background-task screen. |
| 🛡️ **Safe screenshot mode** | Mask names and handles, hide avatars and remove Premium reply decorations in a private chat before sharing a screenshot. |
| 🔔 **Reaction notifications** | Android notifications when another user reacts to your message, including while the app is in the background. |
| ☁️ **Personal media cloud** | Optional upload workflow using a private Telegram channel owned by the current account. |


For the complete user-facing feature catalogue, see [FEATURES.md](FEATURES.md).


## 📦 Current source version


| | |
| --- | --- |
| **Version** | **13.2.2-astra.150** |
| **Telegram base** | **13.2.2** ([upstream source](https://github.com/DrKLO/Telegram/tree/21f7d109da6ab3506c9e9577f98c6a38771ab335)) |
| **Android package** | `org.ghostgram.messenger` — retained to support updates over earlier installed builds without deleting local application data |
| **Published APKs** | [GitHub Releases](https://github.com/FoxCoderGit/AstraGram/releases/latest) |


Version 150 updates plugins, downloads, device music indexing, cloud album selection, chat export and settings backups. See [CHANGE
