# FlClash v0.9.8-pre.1+2（Intel Core 2 Duo E7400 适配版）

这是为你的机器专门编译的 FlClash **预发布版**，基于上游 [chen08209/FlClash](https://github.com/chen08209/FlClash) 的 **v0.9.8-pre.1+2**（2026-12-31 发布，tag `v0.9.8-pre.1+2`）源码。上游最新稳定版仍是 v0.9.7。

## 本机构建信息

- **CPU**：Intel Core 2 Duo E7400（2 核 2 线程，2.80 GHz，SSE4.1，不支持 AVX/AVX2）
- **显卡**：Intel G33/G31（GMA 3100，WDDM 1.0，无 D3D11）
- **系统**：Windows 10 x64 22H2
- **构建方式**：GitHub Actions（windows-2022，Flutter 3.50.3，Go 1.27.3，Rust 1.100.0）
- **目标**：x86-64 基线（不使用 AVX，可在这类老 CPU 上运行）

## 上游 v0.9.8 预发布更新要点（摘录）

- **架构调整**：原 `plugins/native` 拆分为 `plugins/bridge` 与 `plugins/system`；新增独立的 Rust `host` / `cli` 程序（Windows 包内出现 `host/FlClash.exe` 与 `cli/` 目录），并开始支持 iOS 与 HarmonyOS
- **查找（Lookup）**：输入域名即可看到它会命中的规则、节点与解析出的地址
- **DNS**：一键配置「国内 / 国外」分流 DNS；自定义配置按实际解析顺序显示 DNS；修复 DNS 相关若干问题
- **代理**：标记 Core 无法使用的节点；代理可经由本地代理出去；改代理链接时保留未改动字段；显示经过前置代理的分组路径
- **配置与规则**：自定义配置可直接编辑代理与 provider；规则拒绝不支持的扩展匹配；更新 Geo 资源各类提示更准确
- **MITM**：从链接预览模块文本；证书状态显示更稳定；模块可选择出口；支持 macOS / iOS 版本
- **界面**：列表图标更大并统一行尾对齐；窗口会恢复上次的位置与大小；修复切页时黑角闪烁、liquid glass 渲染等；拖拽/滑动/读屏操作多处修复
- **Tailscale**：可用存储的 auth key 重新登录；移除与 exit node 同用的 LAN 访问开关
- **其他**：修复启动/升级中断时丢数据、订阅批量更新、系统代理提示、代理延迟测试等大量问题

（以上为 commit 摘录，完整变更以上游仓库为准）

## 相对上游源码的修改

1. **禁用 Impeller**：`windows/runner/main.cpp` 设置 `project.set_impeller_switch(flutter::ImpellerSwitch::Disabled)`。
   本机 G33/G31 没有 D3D11 设备，官方 Windows 包会因 `Could not create D3D11 device` 直接闪退；禁用后走软件渲染。
2. **补全 CA 证书**：`concord/assets/ca-certificates.crt` 上游为空文件，填入 curl.se 的 `cacert-2026-09-25.pem`（CI 构建时从 `patches/ca-certificates.crt` 覆盖）。
3. **子模块固定提交**：`concord` 与 `plugins/prism_ui` 通过 `.gitmodules` 引用上游仓库，并固定在 v0.9.8-pre.1+2 用的提交上；CI checkout 时自动拉取。
4. **CI 只构建 Windows x64**，并在构建前把 Concord / bridge 插件用的 Rust 工具链裁剪为只装 Windows 目标（缩短构建时间）。

## 安装 / 使用

1. 下载本 Release 里的 `FlClash-*-windows-amd64-portable.zip`；
2. 解压到任意目录（例如 `C:\\apps\\FlClash`），运行 `FlClash.exe`；
3. 首次启动会显示免责声明，同意后即可使用。

> 这是预发布版（`-pre`），可能包含尚不稳定的改动；如需稳妥可继续使用 v0.9.7 稳定版。

> 仅供个人学习与网络调试使用，请遵守当地法律法规。
