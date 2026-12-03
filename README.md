<div align="center">

# ✦ NeonChat

### A new way to stay connected.

**Your conversations. Your community. Your NeonChat.**

A modern client bringing the NeonChat experience to Windows, Linux, and Android.

<br>

[![Version](https://img.shields.io/badge/version-0.15.1%20(LIME)-BFFF00?style=for-the-badge)](https://github.com/markneophytousecond/neonchat/releases)
[![Electron](https://img.shields.io/badge/Electron-36-47848f?style=for-the-badge&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![Windows](https://img.shields.io/badge/Windows-Downloads-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/markneophytousecond/neonchat/releases)
[![Linux](https://img.shields.io/badge/Linux-Multi--Format-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://github.com/markneophytousecond/neonchat/releases)
[![Android](https://img.shields.io/badge/Android-APK-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/markneophytousecond/neonchat/releases)

<br>

**[🌐 Visit NeonChat](https://d9devproject.neocities.org/neonchat/neonchat/)** · **[📦 Download Releases](https://github.com/markneophytousecond/neonchat/releases)** · **[🐛 Report a Bug](https://github.com/markneophytousecond/neonchat/issues)**

</div>

---

## ✦ About NeonChat

NeonChat is a client project developed under **D9 Dev Project**, focused on bringing the NeonChat platform to desktop and mobile environments.

Built with Electron for desktop and Capacitor for Android, NeonChat provides a dedicated application experience across supported devices.

Our goal is to create a convenient, modern communication experience with an emphasis on privacy, user control, and freedom of speech.

## 🚀 Downloads

**Get NeonChat from the official GitHub Releases page.**

### Available release downloads

| Platform | Package | Download |
|:---:|:---:|:---:|
| 🪟 Windows | `.exe` | [Download for Windows](https://github.com/markneophytousecond/neonchat/releases/download/neonchat-0150-win/neonchat-desktop-windows.exe) |
| 🐧 Ubuntu / Debian | `.deb` | [Download for Linux](https://github.com/markneophytousecond/neonchat/releases/download/neonchat-0150-linux/neonchat-desktop-linux.deb) |
| 🤖 Android | `.apk` | [Download for Android](https://github.com/markneophytousecond/neonchat/releases/download/neonchat-0150-android/Neonchat-Android.apk) |

> **Release note:** The direct download links above point to the existing **v0.15.0** release assets. The README describes v0.15.1, so update these links when the corresponding v0.15.1 artifacts have been published.

### Linux package formats

NeonChat aims to support multiple Linux distribution and packaging formats.

| Format | Intended platform | Description |
|---|---|---|
| `.deb` | Ubuntu, Debian, Linux Mint | Installable Debian package |
| `.AppImage` | Many Linux distributions | Portable application format |
| `.tar.gz` | Linux | Compressed application bundle |
| `.rpm` | Fedora, RHEL, openSUSE | RPM package |
| Arch package | Arch Linux | Distribution-specific package, if published |

Additional formats will be listed on the releases page as builds become available.

### Which version should I download?

- **Windows:** Download the `.exe` installer.
- **Ubuntu / Debian:** Download the `.deb` package.
- **Other Linux distributions:** Choose an available package compatible with your distribution.
- **Android:** Download the `.apk` file.
- **macOS:** Check the releases page for a compatible build if one is published.

Always download releases from the official repository.

---

## ✨ Features

### 💬 Dedicated application experience

Access NeonChat through a dedicated application rather than relying exclusively on a browser.

### 🖥️ Multi-platform support

NeonChat provides desktop and mobile clients for supported platforms.

### ⚡ Electron-powered desktop client

The desktop application uses Electron to combine web technologies with desktop application capabilities.

### 📱 Android support

Use NeonChat on compatible Android devices through its dedicated Android application.

### 🔐 Privacy-focused communication

NeonChat includes end-to-end encryption functionality for supported direct-message conversations and attachments.

Encryption capabilities and compatibility depend on the implemented client features and configuration.

### 🎨 Customizable interface

Enjoy a modern interface with themes and other personalization options supported by the application.

### 📦 Multiple package formats

Download a package suited to your operating system and distribution from the official releases page.

### 🔄 Versioned releases

Find published builds, version-specific changes, and updates through GitHub Releases.

---

## 🛠️ Installation

### 🪟 Windows

1. Open [NeonChat Releases](https://github.com/markneophytousecond/neonchat/releases).
2. Download the Windows `.exe` installer.
3. Run the downloaded installer.
4. Follow the installation instructions.
5. Launch NeonChat.

Windows may display security warnings for unsigned applications. Only run installers you trust and have obtained from the official release page.

### 🐧 Ubuntu / Debian / Linux Mint

1. Open [NeonChat Releases](https://github.com/markneophytousecond/neonchat/releases).
2. Download the Linux `.deb` package.
3. Open a terminal in the directory containing the downloaded file.
4. Install it using:

```bash
sudo apt install ./neonchat-desktop-linux.deb
```

Replace the example filename with the actual downloaded filename.

After installation, launch NeonChat from your applications menu if the package provides a desktop entry.

### 🐧 Linux AppImage

If an AppImage is available on the releases page:

1. Download the `.AppImage` file.
2. Open a terminal in the download directory.
3. Make the file executable:

```bash
chmod +x NeonChat-0.15.1.AppImage
```

4. Launch the application:

```bash
./NeonChat-0.15.1.AppImage
```

Replace the example filename with the actual downloaded filename.

Some Linux systems require additional FUSE compatibility libraries to run AppImages.

### 🐧 Linux TAR.GZ

If a `.tar.gz` package is available:

1. Download the archive from [NeonChat Releases](https://github.com/markneophytousecond/neonchat/releases).
2. Extract it:

```bash
tar -xzf NeonChat-0.15.1-linux-x86_64.tar.gz
```

3. Open the extracted directory.
4. Follow any included README instructions to launch the application.

The archive filename and extracted directory depend on the published release.

### 🐧 Fedora / RHEL / openSUSE

If an RPM package is available, download it from the releases page.

For Fedora and compatible systems, a local package can typically be installed using:

```bash
sudo dnf install ./NeonChat-0.15.1-linux-x86_64.rpm
```

Replace the example filename with the actual package name. Package compatibility depends on the target distribution and its dependencies.

### 🏹 Arch Linux

If a compatible Arch package is published, download it from the releases page and follow the package-specific installation instructions.

Do not attempt to install Debian or RPM packages directly through the Arch package manager.

### 🤖 Android

1. Download the [NeonChat Android APK](https://github.com/markneophytousecond/neonchat/releases/download/neonchat-0150-android/Neonchat-Android.apk).
2. Open the downloaded APK on your Android device.
3. If prompted, allow installation from the application you're using to open the APK.
4. Confirm the installation.
5. Open NeonChat.

Android may require permission to install applications from outside the Play Store. Only install APKs from sources you trust.

---

## ⚙️ Built With

| Technology | Purpose |
|---|---|
| [Electron](https://www.electronjs.org/) | Desktop application framework |
| [Node.js](https://nodejs.org/) | JavaScript runtime |
| [electron-builder](https://www.electron.build/) | Desktop application packaging |
| [Capacitor](https://capacitorjs.com/) | Native mobile application integration |
| [Android](https://developer.android.com/) | Android application platform |
| HTML / CSS / JavaScript | Client interface and application logic |
| [FastAPI](https://fastapi.tiangolo.com/) | Backend API framework |
| Python | Backend implementation |

---

## 🧑‍💻 Development

NeonChat is an ongoing project. Development and packaging requirements may change between releases.

For development instructions, inspect the repository's package scripts, project configuration, and dependency files.

Do not commit credentials, private environment files, production databases, or signing keys to the repository.

Bug reports and constructive suggestions are welcome through [GitHub Issues](https://github.com/markneophytousecond/neonchat/issues).

---

## 📋 Release Information

| Property | Value |
|---|---|
| Application | NeonChat |
| Version documented here | `0.15.1` |
| Codename | `LIME` |
| Developer project | D9 Dev Project |
| Desktop framework | Electron |
| Android integration | Capacitor |
| Repository | `markneophytousecond/neonchat` |

For the latest published version and its actual downloadable assets, visit [GitHub Releases](https://github.com/markneophytousecond/neonchat/releases).

---

<div align="center">

## ✦ Stay Connected.

**NeonChat · Version 0.15.1 — LIME**

Developed by **D9 Dev Project**

<sub>Thank you for checking out NeonChat. Every bug report and piece of constructive feedback helps improve the project.</sub>

<br>

**Build. Experiment. Deploy.**

</div>
