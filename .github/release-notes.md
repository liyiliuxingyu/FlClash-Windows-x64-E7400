## FlClash Windows x64 便携版（{{TAG}}）

**由 GitHub Actions 自动构建**，源码含本机适配补丁（Impeller 禁用，软件渲染回退）。

### 本机适配目标
- CPU：**Intel Core 2 Duo E7400**（Wolfdale，2 核 2 线程，SSE4.1，**无 AVX/AVX2**）
- 全部按 **x86-64 基线（SSE2）** 编译：Go 内核 GOAMD64=v1，Rust 默认 x86_64-pc-windows-msvc，MSVC 默认 /arch:SSE2
- 本机 Intel G33/G31 无 D3D11，已禁用 Impeller，回退 Skia 软件渲染

### 文件
- {{ZIP_NAME}}
- SHA256：{{SHA}}

### 使用
解压后双击 FlClash.exe。首次启动显示免责声明；TUN / 系统代理 / Helper 服务需要管理员权限（程序未签名）。

构建链：Flutter {{FLUTTER_VERSION}} / Go {{GO_VERSION}} / windows-2022 自带 MSVC 与 Windows SDK。
