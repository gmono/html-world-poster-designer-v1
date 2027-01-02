# 海报设计师 V1 成品

## 桌面版 1.0.3 · 2027-01-02

- [Windows x64](https://github.com/gmono/html-world-poster-designer-v1/releases/tag/v1.0.3-windows-x64)：完整解压后运行 `nw.exe`。
- [Linux x64](https://github.com/gmono/html-world-poster-designer-v1/releases/tag/v1.0.3-linux-x64)：保留解压权限，在可写目录运行 `./nw`。
- [macOS Intel x64](https://github.com/gmono/html-world-poster-designer-v1/releases/tag/v1.0.3-macos-x64)。
- [macOS Apple Silicon arm64](https://github.com/gmono/html-world-poster-designer-v1/releases/tag/v1.0.3-macos-arm64)：两个 macOS 包均解压后打开 `poster-designer.app`，已作 ad-hoc 签名，未使用 Developer ID 签名或 Apple 公证，首次打开可能受到系统安全检查限制。

保留整个运行目录，不能只搬走 EXE、BIN 或运行时资源。首次启动为空白画板，使用真实文件系统和内嵌服务，代理需自行配置。文档保存在可写目录的 `data/`，macOS 为 `.app` 同级。窗口始终无边框，标题栏使用原生 drag/no-drag 区域。

222 项 Node 回归、每个平台 58 项实际最终成品操作检查均通过。四份包的本地 SHA-256、包内固定源码身份与 Release 服务端附件摘要已交叉核对。报告随各 Release 提供；下载、大小、哈希、构建和发布 run_id 见 [release.json](release.json)。

免费标准 CI：Windows `53221104384`、Linux `53221110833`、macOS 双架构 `53221121185`。固定私有源码提交 `98b610508da1328175429c87d10338abf1cafbfa`，使用专用只读部署密钥；私有源码仓 Actions 关闭。公开 Git 仅保存工作流、说明、清单和校验文件，应用源码与真实配置不进入公开仓。

`.github/workflows/windows.yml`、`linux.yml`、`macos.yml` 构建并在各自平台运行验收；`publish-desktop.yml` 只接受本仓库所有者手动执行且成功的对应构建，核对 58 项报告与已在本地确认的哈希后发布，不重新检出或构建源码。

尚未独立验收：真实第三方模型、手机跨机器 Wi-Fi／真机、系统文件选择器、宿主鼠标拖窗位移、Windows 代码签名与 Windows 10 单独兼容性。drag/no-drag 的声明与计算样式检查不能替代宿主拖窗验收。

历史：[1.0.2 四平台](https://github.com/gmono/html-world-poster-designer-v1/releases?q=v1.0.2)，76 项 Node 回归、每平台 53 项原生检查。

历史：[Windows x64 1.0.1](https://github.com/gmono/html-world-poster-designer-v1/releases/tag/v1.0.1-windows)，10 项接口回归、40 项原生检查。旧 Release 和校验文件保留。
