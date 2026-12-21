# FlClash v0.9.7（Intel Core 2 Duo E7400 适配版）

这个版本是为本机 CPU / 显卡专门编译的 FlClash，基于上游 [chen08209/FlClash](https://github.com/chen08209/FlClash) 的 **v0.9.7**（Concord Rust 内核，2026-12-21）源码。

## 本机构建信息

- **CPU**：Intel Core 2 Duo E7400（2 核 2 线程，2.80 GHz，SSE4.1，不支持 AVX/AVX2）
- **显卡**：Intel G33/G31（GMA 3100，WDDM 1.0，无 D3D11）
- **系统**：Windows 10 x64 22H2
- **构建方式**：GitHub Actions（windows-2022，Flutter 3.50.3，Go 1.27.3，Rust 1.100.0 / 1.99.0）
- **目标**：x86-64 基线（不使用 AVX，可在这类老 CPU 上运行）

## 上游 v0.9.7 更新要点（摘录）

- 新增下拉刷新：订阅更新 / 代理页刷新；工具页重新分组（核心、MITM、设置），证书单独成页
- 主题页显示当前字体与样式，新的应用图标与启动画面
- 仪表盘出口国旗切换动画；用量统计柱状图与代理占比环形图带过渡动画
- 规则编辑：可直接从配置里已有的组/代理中选择目标；缺失代理的规则/映射出口会被拒绝而不是静默回退
- 配置预览按应用顺序列出键；TUN 授权失败时保留开关选择；tailnet 入站端口
- MITM 模块页可选择出口、列表显示读取失败原因并可重试
- Concord 内核：更新内置 Tailscale 至 1.106.3、智能组避开间歇性慢节点、支持 OpenVPN 客户端证书、更新 Firefox/Safari TLS 指纹等

（完整列表见上游 CHANGELOG.md）

## 相对上游源码的修改

1. **禁用 Impeller**：`windows/runner/main.cpp` 设置 `project.set_impeller_switch(flutter::ImpellerSwitch::Disabled)`。
   本机 G33/G31 没有 D3D11 设备，官方 Windows 包会因 `Could not create D3D11 device` 直接闪退；禁用后走软件渲染。
2. **补全 CA 证书**：`concord/assets/ca-certificates.crt` 上游为空文件，填入 curl.se 的 `cacert-2026-09-25.pem`（CI 构建时从 `patches/ca-certificates.crt` 覆盖）。
3. **子模块固定提交**：`concord` 与 `plugins/prism_ui` 通过 `.gitmodules` 引用上游仓库，并固定在 v0.9.7 用的提交上；CI checkout 时自动拉取。
4. **CI 只构建 Windows x64**，并在构建前把 Concord / native 插件用的 Rust 工具链裁剪为只装 Windows 目标（缩短构建时间）。

## 安装 / 使用

1. 下载本 Release 里的 `FlClash-*-windows-amd64-portable.zip`；
2. 解压到任意目录（例如 `C:\\apps\\FlClash`），运行 `FlClash.exe`；
3. 首次启动会显示免责声明，同意后即可使用。

## 校验

- `SHA256SUMS` 文件随 Release 一起提供；
- 也可以查看 `manifest.json` 里核心文件的 SHA-256。

> 仅供个人学习与网络调试使用，请遵守当地法律法规。
