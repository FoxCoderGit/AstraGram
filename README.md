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

Version 150 updates plugins, downloads, device music indexing, cloud album selection, chat export and settings backups. See [CHANGELOG.md](CHANGELOG.md).

The public source uses developer-supplied Telegram API credentials in an ignored local build file. The distributed APK uses server-provided credentials. The public checkout represents the local-credential build variant.

## 🧩 AstraGram additions

The following capabilities are added or extended beyond the standard Telegram Android client.

### Media and productivity

| Feature | Description |
| --- | --- |
| **Video link download** | Optional yt-dlp integration with FFmpeg conversion. A supported public link can be queued as a video and sent after download completes. |
| **Background media tasks** | Queued downloads and uploads continue outside the current chat and are visible in the background-task screen. |
| **Attachment menu layout** | Rearrange supported attachment actions by drag and drop. |
| **Drawing for voice messages** | Optional visual drawing mode for creating a silent voice-message animation. |
| **Yandex Music** | Optional search, favourites and audio sending. Each user signs in with their own Yandex account or token; AstraGram does not ship a shared music account. |

### Messaging and interface

| Feature | Description |
| --- | --- |
| **Safe screenshot mode** | Choose “Hide participant details” from the private chat's three-dot menu to mask names and handles in the existing chat, hide avatars and remove Premium reply decorations. Choose the same item again to restore the normal appearance. Review the conversation before sharing: message content and media can still identify its participants. |
| **Background presence** | Only the foreground account may announce online status; cloud sends use Telegram's scheduled queue independently of ghost-mode settings. |
| **Story capture** | Screenshots and screen recording include story video surfaces. |
| **View-once media copies** | Available cloud-chat media can be sent as a new upload without its original timer. Expired files cannot be recovered. |
| **Reaction notifications** | Android notifications when another user reacts to your message, including while the app is in the background. |
| **Plugins** | Manage optional built-in features and install Python plugins or compatible Elyx archives from files, including attachments in chats and channels. Some exteraGram SDK APIs and Elyx package features are still unavailable. |
| **AstraGram badges** | Server-verified creator and supporter badges with an explanation sheet on tap. |
| **exteraGram supporter badges** | Optional display of supporter badges sourced from the public exteraGram profile service. |

### Reliability and releases

| Feature | Description |
| --- | --- |
| **Signed in-app updates** | Background update checks, `versionCode` comparison, release notes, retry/resume support and APK SHA-256/signature validation before installation. |
| **Personal media cloud** | Optional upload workflow using a private Telegram channel owned by the current account. |
| **Background connection support** | Persistent connection controls intended to improve delivery reliability where Google push services are unavailable. |

## 🔒 Privacy and security

- The public repository does not contain the AstraGram client API values, signing key, administrator credentials, server private keys or user tokens.
- Client API values are supplied through the ignored `astra.local.properties` file and are embedded only into a locally built APK. Anything embedded in an APK can be extracted; never place server passwords or private keys there.
- Releases should be downloaded only from the [official GitHub Releases page](https://github.com/FoxCoderGit/AstraGram/releases/latest) and verified with the published SHA-256 checksum.
- Optional integrations may send requests to their respective external services. Read each provider's terms before using it.

See also the [security policy](SECURITY.md).

## 🚀 Install

Download the APK from the [latest GitHub Release](https://github.com/FoxCoderGit/AstraGram/releases/latest) and verify it against the published SHA-256 checksum before installing. Updates after that are handled in-app, with SHA-256/signature validation before installation.

## 🛠️ Build from source

### Requirements

- Android Studio JDK
- Android SDK 36 and Build Tools 36.0.0
- Android NDK 27.2.12479018
- CMake 3.22.1
- Python 3.11 or newer

### Private client configuration

Copy `astra.local.properties.example` to `astra.local.properties` and set the client values locally. The actual file is ignored by Git.

```properties
astraApiId=YOUR_TELEGRAM_API_ID
astraApiHash=YOUR_TELEGRAM_API_HASH
astraMapsApiKey=YOUR_GOOGLE_MAPS_API_KEY
```

Do not commit this file or add server credentials to it.

### Build command

```powershell
.\gradlew.bat :TMessagesProj_Ghost:assembleDebug -PghostOnly=true -Pandroid.injected.testOnly=false --max-workers=2 --console=plain
```

The APK is written to `TMessagesProj_Ghost/build/outputs/apk/debug/`.

For the project's signed local distribution workflow, use `Tools/build-private-apk.ps1`. It validates the resulting APK before installation or copying to a connected Android device.

## ❓ FAQ

**Is AstraGram affiliated with Telegram?**
No. AstraGram is an independent, unofficial client based on the Telegram for Android source code, and is not affiliated with Telegram, Yandex or exteraGram.

**Where should I download it from?**
Only from the [official GitHub Releases page](https://github.com/FoxCoderGit/AstraGram/releases/latest), verified with the published SHA-256 checksum.

**Why is the package name `org.ghostgram.messenger`?**
It is retained to support updates over earlier installed builds without deleting local application data.

**Can expired view-once media be recovered?**
No. Available cloud-chat media can be sent as a new upload without its original timer, but expired files cannot be recovered.

## 🤝 Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request. Do not include secrets, private account data, session files or APK signing material in reports.

## 📄 License and upstream

This project is based on [Telegram for Android](https://github.com/DrKLO/Telegram). The original licence and notices for Telegram and third-party components remain in this repository. See [LICENSE](LICENSE) and the relevant source directories for details.

---

### More projects by FoxCoderGit

- [stream-browser](https://github.com/FoxCoderGit/stream-browser) — pre-release Android browser on GeckoView with background media downloads.
- [telegram-message-archiver](https://github.com/FoxCoderGit/telegram-message-archiver) — Telegram Business bot that saves deleted and edited private messages.
- [exteragram-plugin-manual](https://github.com/FoxCoderGit/exteragram-plugin-manual) — independent guide to exteraGram plugin development.
- [apk-inspector](https://github.com/FoxCoderGit/apk-inspector) — inspect APK files locally in your browser, no upload.
