<div align="center">

# ✦ NeonChat

### A new way to stay connected.

**Your conversations. Your community. Your NeonChat.**

A modern messaging platform built to bring people together across desktop and mobile, with a focus on privacy, customization, and freedom of speech.

**Developed by D9 Dev Project · Created by Markus Neophytou**

<br>

![Version](https://img.shields.io/badge/version-0.15.1%20(LIME)-8B5CF6?style=for-the-badge)
![Electron](https://img.shields.io/badge/Electron-36-47848F?style=for-the-badge&logo=electron&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Android-8B5CF6?style=for-the-badge)
![Status](https://img.shields.io/badge/status-in%20development-orange?style=for-the-badge)

<br>

[**Download NeonChat**](https://github.com/markneophytousecond/neonchat/releases) · [**Report a Bug**](https://github.com/markneophytousecond/neonchat/issues) · [**View Source Code**](https://github.com/markneophytousecond/neonchat)

</div>

---

## ✦ About NeonChat

NeonChat is a modern messaging project developed under **D9 Dev Project**.

Inspired by contemporary messaging platforms, NeonChat aims to provide a customizable communication experience across desktop and mobile devices.

The project focuses on bringing conversations, communities, and useful communication features together in one place, with a distinctive neon-inspired interface.

### Project goals

- 🔒 **Privacy-focused:** Build with privacy and account security in mind.
- 💬 **Communication:** Support convenient messaging and media sharing.
- 🎨 **Customization:** Personalize the interface and appearance.
- 📱 **Cross-platform:** Bring NeonChat to Windows, Linux, macOS, and Android.
- 🛠️ **Community-driven development:** Improve the project through feedback and feature development.

> **Current version:** `0.15.1 (LIME)`

NeonChat is actively developed, so features, compatibility, and release packages may change between versions.

---

## ✨ Features

### 💬 Messaging and communication

- Real-time messaging.
- Image and file sharing.
- Voice-message support.
- Voice and video calling, where supported.
- User profiles and avatars.
- Profile banners and visual effects.
- Notifications for supported platforms.

### 🔐 Privacy and account security

- Account authentication.
- Two-factor verification support.
- End-to-end encryption features.
- Device linking and account-recovery functionality, where supported.
- Security-focused account management.

**Note:** Encryption and recovery features may have platform-specific requirements. Review the current implementation and documentation before relying on them for sensitive communications.

### 🎨 Personalization

- Custom themes and colors.
- Glass-inspired interface styling.
- Custom chat bubbles.
- Wallpapers.
- Sound settings.
- Profile animations and effects.

### 🛠️ Additional functionality

- QR-based login functionality.
- User badges.
- Administrative tools and reporting features.
- Cross-platform client development.

Features may vary by platform and release.

---

## 💻 Supported Platforms

NeonChat is designed for the following platforms:

| Platform | Intended package formats | Availability |
|---|---|---|
| 🪟 Windows | `.exe`, installer packages | Check Releases |
| 🐧 Linux | `.deb`, `.AppImage`, `.tar.gz`, `.rpm` | Check available builds |
| 🍎 macOS | `.dmg`, `.zip` | Requires a published macOS build |
| 🤖 Android | `.apk` | Check Releases |

Only packages actually published on the [GitHub Releases page](https://github.com/markneophytousecond/neonchat/releases) are available for download.

### Windows

NeonChat's desktop client uses Electron.

Download the Windows executable or installer from the Releases page when available.

### Linux

Linux builds depend on the package formats published for each release.

Supported target formats may include:

- Debian and Ubuntu: `.deb`
- AppImage-compatible distributions: `.AppImage`
- Portable archives: `.tar.gz`
- RPM-based distributions: `.rpm`

Not every format is necessarily available for every version.

### macOS

NeonChat is intended to support macOS desktop users through a compatible desktop build.

Potential package formats include:

- **DMG:** A disk image that users can open to install the application.
- **ZIP:** A compressed archive containing the application.

Builds may be produced for:

- **Apple Silicon:** `arm64`
- **Intel Macs:** `x64`

Actual availability depends on the release artifacts. Building macOS packages generally requires a macOS build environment, such as a compatible GitHub Actions macOS runner. Signing and notarization may also be needed for a smoother installation experience.

**A macOS build is not available merely because the source code supports Electron.** Check Releases for a published, compatible package.

### Android

NeonChat's Android client uses Capacitor to package the web application for Android.

Download the APK from Releases when available.

Android installation may require permission to install applications from the source you use. Only install APKs from sources you trust.

---

## 📥 Download and Installation

### Option 1: Download a Release

Visit:

**[NeonChat Releases](https://github.com/markneophytousecond/neonchat/releases)**

1. Open the release you want.
2. Find the asset matching your operating system.
3. Download the package.
4. Follow the installation instructions for your platform.

### Windows

1. Download the published Windows `.exe` or installer.
2. Open the downloaded file.
3. Follow the installation prompts, if applicable.
4. Launch NeonChat.

### Linux — Debian and Ubuntu

If a `.deb` package is published:

```bash
sudo apt install ./neonchat-linux.deb
```

Replace `neonchat-linux.deb` with the actual downloaded filename.

### Linux — AppImage

If an AppImage is published:

```bash
chmod +x NeonChat.AppImage
./NeonChat.AppImage
```

Replace `NeonChat.AppImage` with the actual filename.

### macOS

If a `.dmg` package is published:

1. Download the macOS disk image.
2. Open the `.dmg` file.
3. Follow the included installation instructions, if provided.
4. Move NeonChat to Applications if the package uses the standard drag-and-drop layout.
5. Launch NeonChat.

If a `.zip` package is published, extract it and follow the instructions included with that build.

Only use a build matching your Mac's processor architecture. Unsigned or unnotarized applications may trigger macOS security warnings.

### Android

1. Download the published `.apk`.
2. Open the downloaded file.
3. Allow installation from that source if Android requests permission.
4. Complete installation.
5. Open NeonChat.

---

## 🧑‍💻 Building from Source

You can explore the source code and build the project locally.

### Prerequisites

Depending on the client you want to build, you may need:

- Git
- Python 3
- Node.js and npm
- Electron
- Java and Android SDK tools for Android builds
- A compatible macOS environment for native macOS packaging

Requirements vary by platform and build target.

### Clone the Repository

```bash
git clone https://github.com/markneophytousecond/neonchat.git
cd neonchat
```

### Desktop Client

The desktop client is based on Electron.

Install the dependencies using the package manager and instructions defined by the desktop client's project configuration.

For example, if the desktop directory contains a `package.json`:

```bash
npm install
```

Then use the build scripts defined in that directory's `package.json`.

**Build scripts and output filenames may differ between releases.** Check the current project files before running a particular build command.

### Android Client

The Android client uses Capacitor.

The Android build generally requires:

- Node.js and npm
- Java
- Android SDK
- Android build tools
- Gradle, as configured by the project

Open the Android project in Android Studio or use the Gradle tasks configured for the repository.

For a debug APK, the usual Gradle task is:

```bash
./gradlew assembleDebug
```

Run it from the Android project's Gradle directory after installing dependencies and synchronizing the Capacitor project.

The generated APK is normally located under the Android project's `app/build/outputs/apk/` directory.

### macOS Builds

To create a native macOS release, use a compatible macOS build environment.

A macOS CI runner, such as one provided by GitHub Actions, can be configured to package the Electron application for the required architecture.

Before publishing, verify:

- The application launches correctly.
- The package matches the intended architecture.
- Required application assets are included.
- Signing and notarization requirements are addressed.
- The published artifact is clearly named.

---

## ⚙️ Backend and Configuration

NeonChat's client functionality depends on the backend services and configuration used by the deployment.

A self-hosted or development setup may require:

- A configured backend.
- Appropriate environment variables.
- Database initialization.
- Upload storage.
- Authentication and verification configuration.
- Notification configuration, if enabled.

### Important security notes

- **Never commit API keys, passwords, private keys, or service-account credentials.**
- Keep secrets in environment variables or an appropriately protected local configuration file.
- Do not publish private production configuration in GitHub releases.
- Configure trusted origins and deployment URLs for the environment in which NeonChat runs.
- Back up persistent data before applying database migrations or changing production configuration.

Backend setup instructions should match the current implementation in the repository.

---

## 🛡️ Privacy and Security

Privacy and account security are important goals for NeonChat.

The project includes or is developing security-related functionality such as authentication, verification, and end-to-end encryption.

However, the presence of a security feature does not automatically guarantee that every communication, device, or deployment is secure.

For responsible use:

- Keep NeonChat updated.
- Download releases from trusted sources.
- Protect your account and verification credentials.
- Review security changes between releases.
- Report suspected vulnerabilities privately to the project maintainer when possible.

Do not use an unverified development build for communications that require independently audited security guarantees.

---

## 🐛 Bug Reports and Feature Requests

Found a bug or have an idea for NeonChat?

Visit the repository's issue tracker:

**[Report an issue](https://github.com/markneophytousecond/neonchat/issues)**

When reporting a bug, include:

- NeonChat version.
- Operating system and version.
- Steps to reproduce the issue.
- Expected behavior.
- Actual behavior.
- Relevant logs or screenshots, with private information removed.

Please avoid publishing passwords, verification codes, tokens, private messages, or other sensitive information in issue reports.

---

## 🗺️ Roadmap

NeonChat is an ongoing development project. Potential areas of continued development include:

- Improving reliability across desktop and mobile.
- Expanding platform-specific release packages.
- Improving the user interface and customization options.
- Strengthening account security and encryption workflows.
- Improving notifications and communication features.
- Improving build automation and release documentation.

Roadmap items are goals, not guarantees of inclusion in a particular release.

---

## 🏗️ Built With

NeonChat uses technologies including:

- **Electron** — Desktop application framework.
- **Capacitor** — Native Android application integration.
- **Python** — Backend development.
- **FastAPI** — Backend API framework.
- **JavaScript, HTML, and CSS** — Client interface and application logic.

Additional libraries and services may be used for authentication, encryption, notifications, and other functionality.

---

## 👨‍💻 Credits

**NeonChat** is developed by **D9 Dev Project**.

- **Project:** NeonChat
- **Developers:** Markus Neophytou, Arseniy Evans, Silantii Ivanchikov, Dmitro Beresten
- **Organization:** D9 Developer Project
- **Version:** 0.15.1
- **Codename:** LIME
- **Repository:** [markneophytousecond/neonchat](https://github.com/markneophytousecond/neonchat)

Built with the goal of creating a modern, customizable messaging experience across platforms.

---

## 📄 License

Check the repository for the applicable license.


---

<div align="center">

### ✦ NeonChat

**Your conversations. Your community. Your NeonChat.**


---

<div align="center">

# 🔥 Something is rising.

### NEONCHAT — PROJECT PHOENIX

**CODENAME: PHOENIX**

A new chapter. A new vision. A complete rebirth.

The next evolution of NeonChat is on the horizon.

Some things are about to change forever.

**This is more than an update.**

*From the ashes, something new will emerge.*

`PROJECT PHOENIX — COMING SOON`

</div>

Made with care by **D9 Dev Project**.

[GitHub Repository](https://github.com/markneophytousecond/neonchat) · [Releases](https://github.com/markneophytousecond/neonchat/releases) · [Report a Bug](https://github.com/markneophytousecond/neonchat/issues)

</div>
