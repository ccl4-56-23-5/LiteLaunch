# LiteLaunch 1.1.0 正式版 · 连续缩放与小字号清晰度

| 组件 | 源码 | 下载 |
| --- | --- | --- |
| LiteLaunch 启动面板 | [本体 1.1.0](sources/LiteLaunch/1.1.0/) | [Windows 安装包](https://github.com/ccl4-56-23-5/LiteLaunch/releases/tag/v1.1.0) |
| EVER 批量重命名 | [插件 1.0.6](sources/LiteLaunchBatchRenamer/1.0.6/) | [独立插件包](https://github.com/ccl4-56-23-5/LiteLaunch/releases/tag/batch-renamer-v1.0.6) |

[分发目录](distribution/)提供在线目录和离线分发所用的内容。

设置菜单中的“页面大小…”支持 50%–150% 连续滑块调节，并可输入精确到 0.01% 的比例。拖动或输入时实时预览；“应用”保存，“取消”、Esc 或关闭窗口恢复进入前的比例、面板位置和滚动位置。“恢复100%”可快速预览默认大小。

页面大小对话框和设置菜单按系统 DPI 保持正常操作尺寸，不随主面板缩到 50%。小尺寸文字增加字重以增强辨识度。应用名称文字直接按最终设备像素绘制并对齐像素，使用 ClearType 网格拟合，标签最小 10 像素；标题最小 11 像素，辅助及底栏最小 9 像素。小尺寸下不足两行的标签改为单行省略，悬停或键盘选中应用时底栏显示对应名称，仍以底栏可用宽度省略。50% 界面可用空间有限，不宣称与 100% 具有相同可读性。

用户已同意在小字体加粗后发布正式版，本版为 1.1.0 正式发行。基座与插件继续独立维护，本次不重建插件，也不降低用户已装插件版本。源仓库保留批量重命名 1.0.6 的独立工程；本体离线目录仍沿用原始批量重命名 1.0.4 和鼠标指针 1.0.1 的包身份，在线目录继续发现较新独立插件。

[1.1.0 正式发行](https://github.com/ccl4-56-23-5/LiteLaunch/releases/tag/v1.1.0)

自动验证、本机安装核验和用户人工验收分别记录。本版新增小字体字重的用户人工验收尚未进行；已运行检查及实际结果以本版交付目录内验证记录为准，不沿用旧版本检查数冒充本版结果。

构建与维护入口为 `sources/LiteLaunch/1.1.0`。Windows 上使用 PowerShell 7、Zig 和 Inno Setup 6，根目录执行 `./build.ps1 -ReusePluginPackages`。先将本体 `plugins/catalog.json` 所列原始插件资产放入解析后的 `output/LiteLaunch/1.1.0`；构建会验证 SHA-256、产品名和版本。

`build-paths.ps1` 自动识别工作区的 `source/LiteLaunch/1.1.0` 布局；缓存写入工作区 `.cache/LiteLaunch/1.1.0`，正式产物写入 `output/LiteLaunch/1.1.0`。独立克隆仓库默认使用仓库内同名目录。可用 `LITELAUNCH_WORKSPACE`、`LITELAUNCH_COMPILER` 和 `LITELAUNCH_INNO_COMPILER` 覆盖环境配置。

主要验证入口为 `qa/run-scale.ps1`、`qa/run-regression.ps1`、`qa/run-plugin-context.ps1`、`qa/run-installer-shutdown.ps1` 和 `qa/verify-update-package.ps1`。安装器保留稳定 AppId 与现有安装目录识别方式；覆盖前正常退出，保留用户配置、插件和启动选项。
