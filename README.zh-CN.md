<p align="center"><img src="assets/banner.svg" alt="AstraGram 横幅" width="100%"></p>

<p align="center">🌐 <a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.zh-CN.md">简体中文</a></p>

<h1 align="center">AstraGram</h1>

<p align="center"><strong>非官方 Telegram Android 客户端，支持 Python 插件、通过 yt-dlp 下载视频，以及应用内签名更新。</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&labelColor=1a1b27" alt="平台：Android">
  <img src="https://img.shields.io/badge/language-Java%20%2B%20Python-ED8B00?style=flat-square&labelColor=1a1b27" alt="语言：Java + Python">
  <a href="https://github.com/FoxCoderGit/AstraGram/releases/latest"><img src="https://img.shields.io/github/v/release/FoxCoderGit/AstraGram?style=flat-square&labelColor=1a1b27&color=2ea043" alt="最新版本"></a>
  <a href="https://github.com/FoxCoderGit/AstraGram/stargazers"><img src="https://img.shields.io/github/stars/FoxCoderGit/AstraGram?style=flat-square&labelColor=1a1b27&color=e3b341" alt="GitHub 星标"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--2.0-blue?style=flat-square&labelColor=1a1b27" alt="许可证：GPL-2.0"></a>
</p>

<p align="center">
  <a href="https://github.com/FoxCoderGit/AstraGram/releases/latest"><strong>下载</strong></a> ·
  <a href="FEATURES.md">功能</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="https://github.com/FoxCoderGit/AstraGram/issues">议题 (Issues)</a> ·
  <a href="SECURITY.md">安全策略</a>
</p>

> **AstraGram** 是一个基于 Telegram for Android 源代码的独立 Android 客户端。它保留了熟悉的 Telegram 使用体验，并增加了可选的媒体、自动化和项目服务工具。
>
> AstraGram 与 Telegram、Yandex 和 exteraGram 均无隶属关系。它们的名称和服务归各自所有者所有。

## ✨ 主要功能

| 功能 | 说明 |
| --- | --- |
| 🐍 **Python 插件** | 管理可选的内置功能，并从文件安装 Python 插件或兼容的 Elyx 压缩包，包括聊天和频道中的附件。部分 exteraGram SDK API 和 Elyx 包功能尚不可用。 |
| 🎬 **视频链接下载** | 可选的 yt-dlp 集成，配合 FFmpeg 转码。受支持的公开链接可作为视频加入下载队列，下载完成后发送。 |
| 🔄 **应用内签名更新** | 后台检查更新、比较 `versionCode`、显示发行说明、支持重试/续传，并在安装前校验 APK 的 SHA-256 和签名。 |
| 🎵 **Yandex Music** | 可选的搜索、收藏和音频发送功能。每位用户使用自己的 Yandex 账号或令牌登录；AstraGram 不内置共享音乐账号。 |
| 📥 **后台媒体任务** | 排队的下载和上传会在当前聊天之外继续进行，并显示在后台任务界面中。 |
| 🛡️ **安全截图模式** | 在分享私聊截图之前，遮蔽姓名和用户名、隐藏头像，并移除 Premium 回复装饰。 |
| 🔔 **表情回应通知** | 当其他用户对你的消息做出表情回应时发送 Android 通知，包括应用处于后台时。 |
| ☁️ **个人媒体云** | 可选的上传流程，使用当前账号拥有的私有 Telegram 频道。 |

完整的用户功能目录见 [FEATURES.md](FEATURES.md)。

## 📦 当前源代码版本

| | |
| --- | --- |
| **版本** | **13.2.2-astra.150** |
| **Telegram 基础版本** | **13.2.2**（[上游源代码](https://github.com/DrKLO/Telegram/tree/21f7d109da6ab3506c9e9577f98c6a38771ab335)） |
| **Android 包名** | `org.ghostgram.messenger` —— 保留此包名，以便在旧版本之上更新时不删除本地应用数据 |
| **已发布的 APK** | [GitHub Releases](https://github.com/FoxCoderGit/AstraGram/releases/latest) |

150 版更新了插件、下载、设备音乐索引、云端相册选择、聊天导出和设置备份。见 [CHANGELOG.md](CHANGELOG.md)。

公开源代码使用开发者在被忽略的本地构建文件中提供的 Telegram API 凭据。分发的 APK 使用服务器提供的凭据。公开仓库对应的是使用本地凭据的构建变体。

## 🧩 AstraGram 的新增功能

以下是相对于标准 Telegram Android 客户端新增或扩展的功能。

### 媒体与效率

| 功能 | 说明 |
| --- | --- |
| **视频链接下载** | 可选的 yt-dlp 集成，配合 FFmpeg 转码。受支持的公开链接可作为视频加入下载队列，下载完成后发送。 |
| **后台媒体任务** | 排队的下载和上传会在当前聊天之外继续进行，并显示在后台任务界面中。 |
| **附件菜单布局** | 通过拖放重新排列受支持的附件操作。 |
| **语音消息绘图** | 可选的视觉绘图模式，用于创建无声的语音消息动画。 |
| **Yandex Music** | 可选的搜索、收藏和音频发送功能。每位用户使用自己的 Yandex 账号或令牌登录；AstraGram 不内置共享音乐账号。 |

### 消息与界面

| 功能 | 说明 |
| --- | --- |
| **安全截图模式** | 在私聊的三点菜单中选择“隐藏参与者信息”，即可遮蔽当前聊天中的姓名和用户名、隐藏头像，并移除 Premium 回复装饰。再次选择同一项可恢复正常外观。分享前请检查对话：消息内容和媒体仍可能暴露参与者身份。 |
| **后台在线状态** | 只有前台账号可以宣告在线状态；云端发送使用 Telegram 的定时队列，与隐身模式设置无关。 |
| **故事捕获** | 截图和录屏包含故事的视频画面。 |
| **阅后即焚媒体副本** | 可用的云端聊天媒体可以作为新的上传发送，不带原始计时器。已过期的文件无法恢复。 |
| **表情回应通知** | 当其他用户对你的消息做出表情回应时发送 Android 通知，包括应用处于后台时。 |
| **插件** | 管理可选的内置功能，并从文件安装 Python 插件或兼容的 Elyx 压缩包，包括聊天和频道中的附件。部分 exteraGram SDK API 和 Elyx 包功能尚不可用。 |
| **AstraGram 徽章** | 经服务器验证的创作者和支持者徽章，点击可查看说明。 |
| **exteraGram 支持者徽章** | 可选显示来自 exteraGram 公开个人资料服务的支持者徽章。 |

### 可靠性与发布

| 功能 | 说明 |
| --- | --- |
| **应用内签名更新** | 后台检查更新、比较 `versionCode`、显示发行说明、支持重试/续传，并在安装前校验 APK 的 SHA-256 和签名。 |
| **个人媒体云** | 可选的上传流程，使用当前账号拥有的私有 Telegram 频道。 |
| **后台连接支持** | 持久连接控制，旨在在 Google 推送服务不可用的环境中提高投递可靠性。 |

## 🔒 隐私与安全

- 公开仓库不包含 AstraGram 客户端 API 值、签名密钥、管理员凭据、服务器私钥或用户令牌。
- 客户端 API 值通过被忽略的 `astra.local.properties` 文件提供，仅嵌入本地构建的 APK。任何嵌入 APK 的内容都可以被提取；切勿在其中放置服务器密码或私钥。
- 发布版本应仅从[官方 GitHub Releases 页面](https://github.com/FoxCoderGit/AstraGram/releases/latest)下载，并用公布的 SHA-256 校验和验证。
- 可选集成可能会向各自的外部服务发送请求。使用前请阅读每个服务提供商的条款。

另见[安全策略](SECURITY.md)。

## 🚀 安装

从 [GitHub 最新发布](https://github.com/FoxCoderGit/AstraGram/releases/latest)下载 APK，安装前用公布的 SHA-256 校验和进行验证。此后的更新在应用内处理，安装前会校验 SHA-256 和签名。

## 🛠️ 从源代码构建

### 环境要求

- Android Studio JDK
- Android SDK 36 和 Build Tools 36.0.0
- Android NDK 27.2.12479018
- CMake 3.22.1
- Python 3.11 或更高版本

### 私有客户端配置

将 `astra.local.properties.example` 复制为 `astra.local.properties`，并在本地设置客户端值。实际文件会被 Git 忽略。

```properties
astraApiId=YOUR_TELEGRAM_API_ID
astraApiHash=YOUR_TELEGRAM_API_HASH
astraMapsApiKey=YOUR_GOOGLE_MAPS_API_KEY
```

请勿提交此文件，也不要在其中添加服务器凭据。

### 构建命令

```powershell
.\gradlew.bat :TMessagesProj_Ghost:assembleDebug -PghostOnly=true -Pandroid.injected.testOnly=false --max-workers=2 --console=plain
```

APK 输出到 `TMessagesProj_Ghost/build/outputs/apk/debug/`。

如需使用项目签名的本地分发流程，请使用 `Tools/build-private-apk.ps1`。它会在安装或复制到已连接的 Android 设备之前校验生成的 APK。

## ❓ 常见问题

**AstraGram 与 Telegram 有隶属关系吗？**
没有。AstraGram 是基于 Telegram for Android 源代码的独立、非官方客户端，与 Telegram、Yandex 和 exteraGram 均无隶属关系。

**应该从哪里下载？**
只能从[官方 GitHub Releases 页面](https://github.com/FoxCoderGit/AstraGram/releases/latest)下载，并用公布的 SHA-256 校验和验证。

**为什么包名是 `org.ghostgram.messenger`？**
保留此包名是为了在旧版本之上更新时不删除本地应用数据。

**已过期的阅后即焚媒体能恢复吗？**
不能。可用的云端聊天媒体可以作为新的上传发送，不带原始计时器，但已过期的文件无法恢复。

## 🤝 参与贡献

提交议题 (issue) 或拉取请求 (pull request) 前，请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。请勿在报告中包含密钥、私人账号数据、会话文件或 APK 签名材料。

## 📄 许可证与上游

本项目基于 [Telegram for Android](https://github.com/DrKLO/Telegram)。Telegram 和第三方组件的原始许可证及声明保留在本仓库中。详情见 [LICENSE](LICENSE) 和相关的源代码目录。

---

### FoxCoderGit 的其他项目

- [stream-browser](https://github.com/FoxCoderGit/stream-browser) —— 基于 GeckoView 的预发布版 Android 浏览器，支持后台媒体下载。
- [telegram-message-archiver](https://github.com/FoxCoderGit/telegram-message-archiver) —— 保存已删除和已编辑私聊消息的 Telegram Business 机器人。
- [exteragram-plugin-manual](https://github.com/FoxCoderGit/exteragram-plugin-manual) —— exteraGram 插件开发的独立指南。
- [apk-inspector](https://github.com/FoxCoderGit/apk-inspector) —— 在浏览器本地检查 APK 文件，无需上传。
