# FlClash（Windows x64 / Intel Core 2 Duo E7400 适配构建）

本仓库是对 [chen08209/FlClash](https://github.com/chen08209/FlClash) **v0.9.8-pre.1+2**（Concord Rust 内核）源码的本地适配构建。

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
4. **CI 只构建 Windows x64**，并在构建前把 Concord / bridge 插件用的 Rust 工具链裁剪为只装本机目标（缩短构建时间）。

## 说明

- 本仓库的 CI 会在推送 `v*` tag 后自动构建 Windows x64 便携版并发布到 Releases；tag 带 `-pre` 时发布为预发布版，应用环境使用 `pre`；稳定 tag 使用 `--env stable`。
- 下载 Release 里的 `FlClash-*-windows-amd64-portable.zip`，解压后运行 `FlClash.exe`。
- 程序为便携版（portable），配置保存在用户目录，不写入程序目录。
- 仅供个人学习与网络调试使用，请遵守当地法律法规。
