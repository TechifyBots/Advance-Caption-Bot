<div align="center">

<img src="https://bannerrender.vercel.app/api?type=waving&height=300&color=gradient&text=𝗔𝗱𝘃𝗮𝗻𝗰𝗲%20𝗖𝗮𝗽𝘁𝗶𝗼𝗻%20𝗕𝗼𝘁&fontAlignY=35&fontSize=80&desc=𝗬𝗼𝘂𝗿%20𝗖𝗵𝗮𝗻𝗻𝗲𝗹𝘀%20|%20𝗬𝗼𝘂𝗿%20𝗦𝘁𝘆𝗹𝗲%20|%20𝗬𝗼𝘂𝗿%20𝗥𝘂𝗹𝗲𝘀&descAlignY=60"/>

<p align="center">

**Advance Caption Bot** is a simple and powerful **Telegram bot** that customizes channel posts with **captions, buttons,** and **more.**

⚡ Fast • ⚙️ Flexible • 🎨 Customizable
</p>


[![Last Commit](https://img.shields.io/github/last-commit/TechifyBots/Advance-Caption-Bot?style=for-the-badge)](https://github.com/TechifyBots/Advance-Caption-Bot/commits)
<br>
[![GitHub Stars](https://img.shields.io/github/stars/TechifyBots/Advance-Caption-Bot?style=for-the-badge)](https://github.com/TechifyBots)
[![GitHub Forks](https://img.shields.io/github/forks/TechifyBots/Advance-Caption-Bot?style=for-the-badge)](https://github.com/TechifyBots/Advance-Caption-Bot/fork)
<br>
[![Repo Size](https://img.shields.io/github/languages/code-size/TechifyBots/Advance-Caption-Bot?style=for-the-badge&color=8B5CF6)](https://github.com/TechifyBots/Advance-Caption-Bot)
<br>
[![Telegram Bot](https://img.shields.io/badge/Telegram-Bot-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://telegram.me/AdvanceCaptionBot)

</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/TechifyBots/TechifyBots/main/assets/divider.svg" width="600" alt="divider"/>
</p>

## 📑 Table of Contents

- 🌸 **[Overview](#-overview)**
- ✨ **[Features](#-features)**
- 🎥 **[Quick Start](#-quick-start)**
- ⚙️ **[Configuration](#-configuration)**
- 🤖 **[Commands](#-commands)**
- 🚀 **[Deployment](#-deployment)**
- 🤝 **[Contributing](#-contributing)**
- 📄 **[License](#-license)**
- 💬 **[Updates & Support](#-updates--support)**
- 👨‍💻 **[Author](#-author)**

---

## 🌸 Overview

**Advance Caption Bot** helps customize your Telegram channel posts with **advanced captions, custom buttons, reactions,** and **automatic formatting.**

Make every channel post more attractive with **flexible customization tools.**

> *✨ Transform ordinary channel posts into beautifully customized content!*

#### 🤔 Why Choose This Project?

- 🎨 **Custom Captions:** Set personalized captions for your channel posts.
- 🔘 **Interactive Buttons:** Add stylish buttons with different button styles.
- ❤️ **Reactions Support:** Enable or disable reactions on channel posts.
- ⚙️ **Advanced Formatting:** Manage hashtags, prefix, suffix, and word replacements.

#### 🔄 How It Works

1. 📥 **Post Detection:** Detects new posts published in your channel.
2. ⚙️ **Settings Check:** Retrieves your saved channel preferences.
3. 🎨 **Content Customization:** Applies captions, formatting, buttons, and other settings.
4. 📤 **Post Processing:** Delivers customized posts with your configured features.

---

## ✨ Features

- 🎨 **Custom Captions** – Set personalized captions for channel posts.
- 🔘 **Inline Buttons** – Add custom buttons with different styles.
- ❤️ **Post Reactions** – Enable or disable channel post reactions.
- 🏷️ **Hashtag Management** – Automatically add hashtags for audio, quality, and year.
- 🔤 **Prefix & Suffix** – Add custom text before or after captions.
- 🔄 **Word Replacement** – Replace specific words with custom text.
- 🗑️ **Word Removal** – Automatically remove unwanted words from captions.
- 🖼️ **Custom Stickers** – Add stickers to your channel posts.
- 🧹 **Auto Clean** – Automatically clean up configured channel content.
- 📋 **Settings Management** – Configure features individually for each channel.
- ♻️ **Quick Reset** – Reset all channel settings to their defaults.
- 💾 **MongoDB Storage** – Securely stores channel settings and bot data.
- 🔑 **Settings Backup & Restore** – Copy settings between channels using one-time keys valid for 10 minutes.
- 📊 **Bot Statistics** – View bot usage statistics.
- 📣 **Owner Broadcast** – Broadcast messages to bot users.

---

## 🎥 Quick Start

New to this project?

Watch this short video to understand **what the bot is**, **why it's useful**, **how it works**, explore its **key features**, and learn the **required configuration** before deployment.

📺 **Watch on YouTube: *[Project Overview](https://youtu.be/G8Nk01i0N8c)***

---


## 📝 Configuration


| Variable | Description |
|:---------|:------------|
| `API_ID` | Telegram API ID |
| `API_HASH` | Telegram API Hash |
| `BOT_TOKEN` | Telegram Bot Token |
| `DB_URI` | MongoDB URI |
| `ADMIN` | Telegram User ID |
| `PICS` | Start Images |
| `EMOJIS` | Enter your custom Emojis |
| `IS_FSUB` | Enable / Disable Force Subscribe |
| `FSUB_EXPIRE` | Force Subscribe Expire Time |
| `AUTH_CHANNELS` | Force Subscribe Channels |
| `AUTH_REQ_CHANNELS` | Request FSUB Channels |
| `LOG_CHANNEL` | Log Channel ID |
| `BIN_CHANNEL` | Bin Channel ID |
| `VERSION` | Bot Version |
| `PING_URL` | Service URL for Keep-alive |
| `SOURCE_CODE` | GitHub repository URL |


### 📚 Setup Guides

- 🔑 **Telegram API ID & API Hash** — [Watch Tutorial](https://youtu.be/y5FwAobQ-Kc)
- 🤖 **Bot Token** — [Watch Tutorial](https://youtu.be/rUEKDOSPFho)
- 🍃 **MongoDB Database** — [Watch Tutorial](https://youtu.be/j8LIuM7vv18)

---

## 🤖 Commands

<details>
<summary><b>👤 User Commands</b></summary>

```text
start - Start the bot.
help - Get the bot usage guide.
setcap - Set a custom caption.
delcap - Remove the custom caption.
react - Enable post reactions.
reactoff - Disable post reactions.
btns - Set custom inline buttons.
btnsoff - Remove inline buttons.
setsticker - Set a custom sticker.
clearsticker - Remove the custom sticker.
hashtag - Enable hashtags for selected fields.
showhashtag - View enabled hashtag fields.
clearhashtag - Disable hashtags.
prefix - Set a custom prefix.
prefixoff - Clear the custom prefix.
suffix - Set a custom suffix.
suffixoff - Clear the custom suffix.
replace - Set or append word replacement rules.
replaceoff - Clear replacement rules.
remwords - Set or append words to remove.
remwordsoff - Clear removal words.
autoclean - Enable auto-clean.
autocleanoff - Disable auto-clean.
getkey - Generate a settings backup key.
apply - Apply settings using a backup key.
reset - Reset all channel settings.
details - View all configured channel settings and caption formats.

```
</details>

<details>
<summary><b>🔒 Owner Commands</b></summary>

```text
ban - to ban a user.
unban - to unban a user.
banned - to check banned users.
maintenance - Toggle maintenance mode
broadcast - Broadcast messages to all bot users.
```
</details>

---

## 🚀 Deployment

Need help deploying this project? We've got you covered.

> [!TIP]
> 📺 **Complete Deployment Playlist** — Follow the step-by-step video tutorials to get started.
>
> **▶ [Watch on YouTube](https://www.youtube.com/playlist?list=PLQrMSile4s5UnIEvWyKM1MKFuNg8Wfh2S)**

---

## 🤝 Contributing

*Contributions are always appreciated! ❤️*

| 🐞 **Report Bugs** | 💡 **Suggest Features** | 🚀 **Submit PRs** |
|:------------------:|:-----------------------:|:-----------------:|
| Found an issue? | Have an idea? | Ready to contribute? |
| **[Open Issue](https://github.com/TechifyBots/Advance-Caption-Bot/issues)** | **[Open Discussion](https://github.com/TechifyBots/Advance-Caption-Bot/issues)** | **[Fork & Submit](https://github.com/TechifyBots/Advance-Caption-Bot/fork)** |

> [!IMPORTANT]
> *Before opening an issue, please ensure you're using the **[latest version](https://github.com/TechifyBots/Advance-Caption-Bot)** and have followed the **[deployment guide](https://www.youtube.com/playlist?list=PLQrMSile4s5UnIEvWyKM1MKFuNg8Wfh2S)**.*

---

## 📄 License

<p align="center">
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="License" />
  </a>
</p>

> [!WARNING]
> *This project is intended **strictly for educational purposes only**. The author is **not responsible** for any misuse or abuse. Please comply with all applicable laws and the terms of any third-party services. If you modify or redistribute this project, please provide proper credit to the original repository.*

See the **[LICENSE](./LICENSE)** file for complete details.

---

## 🫂 Updates & Support

<div align="center">

<a href="https://telegram.me/TechifyBots"><img src="https://tgcards.vercel.app/?username=TechifyBots&theme=light&verified=true" alt="Channel"></a>
<br>
<a href="https://telegram.me/TechifySupport"><img src="https://tgcards.vercel.app/?username=TechifySupport&theme=light" alt="Group"></a>

</div>

---

## 👤 Author

<p align="center">
  <b style="font-size: 5.5em;">Rahul Dhankhar</b>
  <br/>
  <sub><i>Full Stack Developer • Open Source Maintainer</i></sub>
<br/><br/>
<a href="https://github.com/TechifyBots"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="https://telegram.me/ImRahulDhankhar"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"></a>
<a href="https://instagram.com/ImRahulDhankhar"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white"></a>
<a href="https://youtube.com/@TechifyBots"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white"></a>
<br>
<a href="https://techifybots.github.io/PayWeb">
  <img src="https://img.shields.io/badge/💖-Support_Development-ff4d6d?style=for-the-badge">
</a>
</p>

> [!NOTE]
> *This project is open source. Please don't rebrand or sell it as your own.*

---

<div align="center">
  <p align="center">
    <b>Made With ❤️ by Rahul Dhankhar</b>
    <br/><br/>
    <sub><i>© TechifyBots. All Rights Reserved.</i></sub>
  </p>
</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/TechifyBots/TechifyBots/main/assets/footer.svg" width="600" alt="footer"/>
</p>