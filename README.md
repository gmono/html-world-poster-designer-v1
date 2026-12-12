# 海报设计师 V1 成品

[Windows x64 1.0.1 Release](https://github.com/gmono/html-world-poster-designer-v1/releases/tag/v1.0.1-windows) · [直接下载便携 ZIP](https://github.com/gmono/html-world-poster-designer-v1/releases/download/v1.0.1-windows/poster-designer-1.0.1-windows-x64.zip)

完整解压后运行 `poster-designer-1.0.1-windows-x64/nw.exe`，保留同目录 DLL、BIN 和资源。首次启动为空白画板，文档保存在 `data/`，目录需可写。

[免费 Windows CI](https://github.com/gmono/html-world-poster-designer-v1/actions/runs/48984751485) 已通过 10 项接口回归和 40 项实际成品操作检查；只读部署密钥拉取固定提交的私有源码，源码不进入公开 Git 或发行包。成品 SHA-256：`eaa61422334766a1b7b441eb05f3a35f28320602c8e1231cc2185e2a747a1355`。源码身份、字节数和边界见 [release.json](release.json)。

`.github/workflows/windows.yml` 负责构建与原生运行验收；`publish-windows.yml` 从本仓库成功构建下载 artifact，核对运行报告与已确认哈希后发布 ZIP。发布仅所有者手动执行，填写构建 run_id 和 SHA-256；不检出应用源码。
