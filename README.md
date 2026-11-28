# FlClash 自编译版（Windows x64 · Intel Core 2 Duo E7400）

本仓库是 [FlClash](https://github.com/chen08209/FlClash) v0.9.5 的源码副本（子模块源码已作为普通目录一并收录），
并针对下面这台机器做了本地编译适配。**发布产物是 Release 里的便携包，不是安装器。**

## 本机构建说明

| 项目 | 值 |
| --- | --- |
| CPU | **Intel Core 2 Duo E7400**（Wolfdale，2 核 2 线程，SSE4.1，**无 AVX/AVX2**） |
| 系统 | Windows 10 x64（19045） |
| 显卡 | Intel G33/G31（GMA 3100，WDDM 1.0，无 D3D11） |
| 构建链 | Flutter 3.50.1 / Go 1.27.4（GOAMD64=v1 基线）/ Rust 1.99.0 与 1.100.1（x86_64-pc-windows-msvc）/ MSVC 14.44 / Windows SDK 10.0.26100 |
| 产物 | Release 附件（CI 构建）：`FlClash-<tag>-windows-amd64-portable.zip` |
| SHA256 | 见 Release 说明；每次 GitHub Actions 构建都会计算并写入 |

### 下载

- Release：<https://github.com/liyiliuxingyu/FlClash-Windows-x64-E7400/releases/tag/v0.9.5-e7400>

### 为了在这台机器上运行做的改动

1. **CPU 兼容**：全部按 x86-64 基线（SSE2）编译——Go 内核保持默认 `GOAMD64=v1`，Rust 使用默认 `x86_64-pc-windows-msvc` 目标特性，MSVC 使用默认 `/arch:SSE2`。因此在 Core 2 Duo 这类只有 SSE4.1、没有 AVX 的老 CPU 上可以运行；按 AVX2/x86-64-v3 编译的二进制在这类机器上会因非法指令无法启动。
2. **显卡兼容**：本机 Intel G33/G31 不支持 D3D11，Flutter 默认的 Impeller 渲染器无法创建 EGL 上下文。`windows/runner/main.cpp` 中增加了
   `project.set_impeller_switch(flutter::ImpellerSwitch::Disabled);`
   让引擎回退到软件渲染（Skia CPU 光栅化），窗口可以正常打开、可交互，但动画会偏慢。换到支持 D3D11 的机器时删掉该行即可恢复 GPU 加速。
3. **构建前置资源**：补入了官方 CI 在构建时才下载的 CA 证书包（`cacert-2026-09-25.pem`，SHA256 `a41b5d356aea97a529fe27e0f7316d2f9d946d75927476cf9cf1b90637d00505`），并把 `sqlite3` 预编译 DLL 放入 Dart hooks 缓存（已校验官方 SHA256）。
4. 本仓库删除了上游的 GitHub Actions workflow（避免导入后误触发 CI），其余工程文件保持上游结构。

### 自动构建（GitHub Actions）

源码里的本机适配（x86-64 基线编译、禁用 Impeller 走软件渲染、内置 CA 证书包）已随仓库提交。工作流 `.github/workflows/build-windows.yml` 会在下面两种情况自动构建并发布 Release：

- 推送 `v*` 标签（例如 `git tag v0.9.5-e7400 && git push origin v0.9.5-e7400`）
- 在 Actions 页面手动触发 `Build Windows x64 Release`，填写标签与应用环境（默认 stable）

产物：`FlClash-<tag>-windows-amd64-portable.zip`（Windows x64 便携包，Flutter 3.50.1 + Go 1.27.4 + windows-2022 自带 MSVC/Windows SDK），同时上传 `SHA256SUMS` 与 `manifest.json`，Release 说明里会写入 SHA256 和 CPU 适配信息。

### 运行

解压便携包后双击 `FlClash.exe`。首次启动会显示免责声明；使用 TUN / 系统代理 / Helper 服务需要管理员权限（本程序未签名，UAC 会提示）。

### 重新编译（Windows）

需要 Flutter 3.50.x、Go 1.27.x、Rust（rustup，含 `x86_64-pc-windows-msvc` 目标）和 Visual Studio 2022 Build Tools（MSVC / CMake / Ninja / Windows SDK）：

```
flutter pub get
dart tool/package.dart windows --targets zip
```

产物在 `dist/`。

---

# 上游 FlClash 说明（Upstream README）

<div align="center">

<img src="assets/images/icon.png" alt="FlClash" width="88">

# FlClash

A multi-platform proxy client based on ClashMeta. Simple to use, open source and ad-free.

**English** · [简体中文](README_zh_CN.md)

[![Release](https://img.shields.io/github/v/release/chen08209/FlClash?style=flat-square&label=release)](https://github.com/chen08209/FlClash/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/chen08209/FlClash/total?style=flat-square&logo=github)](https://github.com/chen08209/FlClash/releases)
[![License](https://img.shields.io/github/license/chen08209/FlClash?style=flat-square)](LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-channel-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/FlClash)

[Website](https://chen08209.github.io/FlClash) · [Download](#download) · [Changelog](CHANGELOG.md) · [Build from source](#build-from-source)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="snapshots/preview-dark.png">
    <img alt="FlClash dashboard on a MacBook and a phone" src="snapshots/preview.png" width="92%">
  </picture>
</p>

## Features

- **One app for Android, Windows, macOS and Linux**, with x64 and ARM64 builds on the desktop.
- **mihomo (Clash.Meta) core** with rule routing, proxy groups, latency tests, system proxy and TUN mode.
- **Profiles** from a subscription link or a file, with a built-in editor, override scripts, and custom rules,
  proxies and proxy groups.
- **Live views** of connections, requests, DNS queries and logs.
- **Material You design with Apple-style interaction**: dynamic color, light and dark themes, continuous corners,
  sheets that snap between heights, and layouts that adapt from phones to desktops.
- **Backup and restore** through WebDAV or a local file.
- **Platform touches**: a Quick Settings tile, per-app proxy and Android TV support on Android; a tray menu and
  global hotkeys on the desktop.
- **Open source and ad-free**, licensed under GPL-3.0.

## Download

Get the latest build from [GitHub Releases](https://github.com/chen08209/FlClash/releases/latest), or open the
[website](https://chen08209.github.io/FlClash#download), which picks the right file for your device.

| Platform | Packages | Notes |
| --- | --- | --- |
| Android | APK for `arm64` (arm64-v8a), `armv7` (armeabi-v7a) and `amd64` (x86_64) | Most phones use `arm64`. Also on the F-Droid repository below. |
| Windows 10 and later | Installer (`.exe`) or portable `.zip`, for x64 and ARM64 | Pick ARM64 on Snapdragon and other ARM laptops. |
| macOS 12 and later | DMG for Apple Silicon and Intel | Also on Homebrew. |
| Linux | `.deb`, `.rpm` and AppImage, for x64 and ARM64 | See the tray note below. |

<p>
  <a href="https://chen08209.github.io/FlClash-fdroid-repo/repo?fingerprint=789D6D32668712EF7672F9E58DEEB15FBD6DCEEC5AE7A4371EA72F2AAE8A12FD"><img alt="Get it on F-Droid" src="snapshots/get-it-on-fdroid.svg" height="56"></a>
  <a href="https://github.com/chen08209/FlClash/releases/latest"><img alt="Get it on GitHub" src="snapshots/get-it-on-github.svg" height="56"></a>
</p>

**Homebrew**

```bash
brew tap chen08209/tap
brew install --cask flclash
```

**macOS first launch**

The app is not notarized, so macOS refuses to open it the first time. After dragging it to Applications, run
`xattr -dr com.apple.quarantine /Applications/FlClash*.app`, or choose Open Anyway under System Settings > Privacy &
Security. Later updates install from inside the app.

**Linux tray icon**

The tray icon is a StatusNotifierItem. KDE Plasma, XFCE and most panels show it as is; GNOME needs the
AppIndicator and KStatusNotifierItem Support extension.

**Unattended desktop**

FlClash starts the core only after the disclaimer is accepted. Where nobody can click it, such as a container, set
`FLCLASH_ACCEPT_DISCLAIMER=1` in the app's environment to accept it on first launch.

## Usage

**Import a profile from a link.** Opening a link in this form imports the subscription into FlClash. The `clashmeta://`
and `flclash://` schemes work the same way.

```text
clash://install-config?url=<URL-encoded subscription link>
```

**Automate on Android.** Tasker, MacroDroid and similar apps can start, stop or toggle the proxy by starting an
activity with one of these actions:

```text
com.follow.clash.action.START
com.follow.clash.action.STOP
com.follow.clash.action.TOGGLE
```

From a computer, the same works over adb:

```bash
adb shell am start -a com.follow.clash.action.TOGGLE
```

## Build from source

You need [Flutter](https://docs.flutter.dev/get-started/install) 3.50 (release builds use 3.50.1),
[Go](https://go.dev/dl/) 1.27 and [Rust](https://rustup.rs/) installed through rustup. Each platform builds on its own
host, except Android, which builds anywhere.

```bash
git clone --recursive https://github.com/chen08209/FlClash.git
cd FlClash
flutter pub get
dart run tool/package.dart android   # or windows, macos, linux
```

Packages land in `dist/`. The Go core and the Rust libraries are compiled as part of the Flutter build.

| Platform | Also needed |
| --- | --- |
| Android | Android SDK with the NDK. Add `--arch arm64` to build a single ABI. |
| Windows | GCC (MinGW-w64) for the core and [Inno Setup](https://jrsoftware.org/isinfo.php) 6 for the installer. |
| macOS | Xcode and Node.js. The script installs `appdmg` through npm. |
| Linux | Debian or Ubuntu. The script installs the build packages with apt and downloads `appimagetool`. |

Run `dart run tool/package.dart --help` for the remaining options, such as `--targets` to build only some package formats or `--dry-run` to list the files a run would write.

## Support

Starring the repository is the easiest way to support the project. Questions and announcements go to the
[Telegram channel](https://t.me/FlClash); bugs and feature requests go to
[GitHub Issues](https://github.com/chen08209/FlClash/issues).

<a href="https://star-history.com/#chen08209/FlClash&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=chen08209/FlClash&type=Date&theme=dark">
    <img alt="Star history" src="https://api.star-history.com/svg?repos=chen08209/FlClash&type=Date" width="640">
  </picture>
</a>

## License

FlClash is released under the [GPL-3.0 license](LICENSE).
