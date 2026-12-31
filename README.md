# InkLeaf 墨叶

轻量、离线的 Windows x64 Markdown 编辑器。

**[从 main 分支下载 InkLeaf.zip](https://raw.githubusercontent.com/wuyh410/InkLeaf-win64/main/InkLeaf.zip)** · [查看全部版本与更新说明](https://github.com/wuyh410/InkLeaf-win64/releases)

## 使用方法

1. 下载 `InkLeaf.zip` 并将里面的 `InkLeaf.exe` 解压到有写入权限的文件夹。
2. 双击 `InkLeaf.exe` 运行，无需安装或单独安装 .NET。
3. 按 `Ctrl+O` 打开 Markdown 文档，或将文件拖入窗口。

## 功能

- 编辑时实时显示 Markdown 样式与增量语法高亮，支持查找替换（`Ctrl+H`）、有序列表（`1.`）自动重排、拖图归档与智能 URL 粘贴，可随时切换阅读模式。
- 通过文件侧栏和章节大纲浏览笔记，支持同时打开/关闭多个项目文件夹、悬浮快搜（`Ctrl+P` / `Ctrl+Shift+F`）与多标签后台预热。
- 解压后的单文件 `InkLeaf.exe` 采用未压缩 mmap + Composite ReadyToRun 速度优先打包，首次打开分段的超长文档时首屏排版完成后即可编辑。

## 更新

关闭 InkLeaf，下载新版 `InkLeaf.zip` 并解压替换原来的 `InkLeaf.exe`。保留同目录的 `.inkleaf` 文件夹即可沿用个人设置。

本仓库仅用于分发 Windows x64 版本。如果无法访问 Releases，可直接使用页面上方的 main 分支压缩包直链。也可通过 [Release 下载最新压缩包](https://github.com/wuyh410/InkLeaf-win64/releases/latest/download/InkLeaf.zip)。
