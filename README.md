# FlClash（Windows x64 / Intel Core 2 Duo E7400 适配构建）

本仓库是对 [chen08209/FlClash](https://github.com/chen08209/FlClash) **v0.9.6-pre.2**（Concord Rust 内核）源码的本地适配构建。

## 适配目标机器

| 项目 | 配置 |
| --- | --- |
| CPU | Intel Core 2 Duo E7400（2 核 2 线程，2.80 GHz，SSE4.1，无 AVX/AVX2） |
| 显卡 | Intel G33/G31（GMA 3100，WDDM 1.0，无 D3D11） |
| 系统 | Windows 10 x64 22H2 |

## 相对上游的修改

1. **禁用 Impeller**（`windows/runner/main.cpp`）：本机没有 D3D11 设备，官方 Windows 包会闪退，禁用后使用软件渲染。
2. **补全 CA 证书**（`patches/ca-certificates.crt` → CI 构建时覆盖 `concord/assets/ca-certificates.crt`）：上游是空文件，填入 `cacert-2026-09-25.pem`。
3. **子模块**：`concord`（Concord 内核）与 `plugins/prism_ui` 通过 `.gitmodules` 引用上游仓库，并固定在构建用的提交上；CI checkout 时自动拉取。
4. **CI 只构建 Windows x64**，并在构建前把 Rust 工具链裁剪为只装本机目标（缩短构建时间）。

## 下载

到本仓库的 [Releases](../../releases) 页面下载最新的 `FlClash-*-windows-amd64-portable.zip`，解压后运行 `FlClash.exe`。

## 自行构建

需要：Windows x64、VS2022 Build Tools（含 CMake/Ninja/Windows SDK）、Flutter 3.50.2、Go 1.27.3、Rust、NASM、MinGW gcc、LLVM（libclang）。

```powershell
git clone --recursive https://github.com/liyiliuxingyu/FlClash-Windows-x64-E7400.git
cd FlClash-Windows-x64-E7400
# 与 CI 相同的补丁步骤：复制 CA、裁剪 rust-toolchain.toml（见 .github/workflows/build-windows.yml）
flutter pub get
dart tool/package.dart windows --targets zip --env stable --tag v0.9.6-pre.2
# 产物在 dist/ 目录
```

## 说明

- 程序为便携版（portable），配置保存在用户目录，不写入程序目录。
- 仅供个人学习与网络调试使用，请遵守当地法律法规。
