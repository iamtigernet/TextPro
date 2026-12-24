# TextPro 中文文本批处理工具

> 致敬经典《TextPro 中文文本批处理程序》的跨平台免费开源重制与增强版。  
> 当前版本：**v2.0.0**（发布日期：2026-12-23）｜ 全程本地离线运行，零数据上传

[![在线体验](https://img.shields.io/badge/在线网页版-即开即用-0D7377?style=flat-square)](https://iamtigernet.github.io/TextPro/)
[![Releases](https://img.shields.io/github/v/release/iamtigernet/TextPro?style=flat-square&label=最新版本)](https://github.com/iamtigernet/TextPro/releases/latest)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

## 项目简介

经典《TextPro 中文文本批处理程序》最初面向佛经与古籍文本整理需求开发，凭借轻量绿色、高效批量处理能力逐步发展为广受欢迎的通用中文文本处理工具。

本项目在完整传承 TextPro 核心处理逻辑的基础上，面向现代多设备使用场景进行了跨平台开源重制与功能增强，统一提供 **在线网页版**、**浏览器扩展版（Chrome / Edge）**、**Windows 11 64 位轻量便携版** 与 **Android 原生版** 四种形态：

- **全平台绿色离线**：Windows 版为单文件免安装独立程序（约 200 KB），网页版为单文件零外部依赖离线应用，所有文本均在本地设备处理，不上传任何服务器。
- **多编码精准读写**：支持 UTF-8 / UTF-8 BOM / GBK / GB18030 / Big5 / UTF-16 LE / BE 编码自动识别、转换与导出。
- **简繁转换增强（Calibre 词库）**：针对普通简繁转换中“一简对多繁 / 一繁对多简”导致的丢字（如「後来」）、错换（如「著名→着名」「甚麽→什麽」）及直角引号未转换问题，内置 **5,059 条 Calibre 校正词库**（3,697 条单字映射 + 1,357 条词组上下文校正 + 4 条直角引号规则），并支持导入自定义 `.csr` 词库文件。
- **全套文本批处理能力**：内置正则查找替换、自定义批量替换表（支持 TSV 导入/导出）、智能段落重排、空行与 HTML 清理、行去重/排序/筛选、多文件合并、按行数/份数/大小/章节正则拆分导出 ZIP、LCS 文本差异对比及 TTS 语音朗读。

## 在线体验与标准下载

- **在线网页版（推荐免安装，手机/电脑通用）**：[https://iamtigernet.github.io/TextPro/](https://iamtigernet.github.io/TextPro/)
- **全部历史版本与校验文件**：[https://github.com/iamtigernet/TextPro/releases/latest](https://github.com/iamtigernet/TextPro/releases/latest)

| 平台版本 | 适用环境 | 形态说明 | 最新版直链下载 |
| :--- | :--- | :--- | :--- |
| **在线网页版** | 任意现代浏览器 | GitHub Pages 在线访问，全程本地离线运算 | [立即打开在线版](https://iamtigernet.github.io/TextPro/) |
| **离线网页单文件** | Windows / macOS / Linux / 手机 | 单个 `.html` 文件，下载后双击即可断网使用 | [TextPro-Web-Offline.html](https://github.com/iamtigernet/TextPro/releases/latest/download/TextPro-Web-Offline.html) |
| **浏览器扩展版** | Chrome / Edge（Manifest V3） | 侧边栏常驻 + 网页划词右键一键发送处理 | [TextPro-Extension-MV3.zip](https://github.com/iamtigernet/TextPro/releases/latest/download/TextPro-Extension-MV3.zip) |
| **Windows 11 便携版** | Windows 10 / 11 64 位（x64） | `.NET Framework 4.8` WPF 绿色免安装单文件 | [TextPro-Win11-x64.zip](https://github.com/iamtigernet/TextPro/releases/latest/download/TextPro-Win11-x64.zip) |
| **Android 原生版** | Android 8.0+（arm64-v8a） | Kotlin + Jetpack Compose 原生应用，支持系统 TTS | [TextPro-Android-arm64.apk](https://github.com/iamtigernet/TextPro/releases/latest/download/TextPro-Android-arm64.apk) |

## 核心功能一览

1. **编辑、编码与语音朗读**：大文本编辑、拖拽打开本地文件、多编码切换导出、多步撤销、字符/中文/英文/行数统计、可调语速 TTS 语音朗读。
2. **简繁与字符转换**：内置 4,391 字基础简繁对照表、全角/半角互转、中英文标点互转、英文大小写转换。
3. **简繁转换增强**：独立模块，采用单字映射 + 词组上下文校正双通道引擎，同步支持直角引号（「」『』 ↔ “”‘’）转换与外部 `.csr` 词库导入。
4. **排版整理与行处理**：智能段落重排（段首缩进两格）、删空行/合并连续空行、去首尾空格、去除 HTML 标签、行去重、4 种排序、批量添加行首尾、删首尾行、关键词/正则筛选行、LF/CRLF 换行符转换。
5. **查找替换与自定义替换表**：支持正则表达式与分组引用（`$1`、`
`、`	`）、实时匹配计数；支持自定义多条替换规则持久化保存与 TSV 导入导出。
6. **多文件批处理**：多文件有序合并、按行数/份数/KB/章节正则自动拆分并打包为 ZIP、多文件批量转码与增强简繁转换。
7. **文本对比与操作日志**：LCS 算法逐行差异对比，完整记录每步处理历史。

## 各端安装与使用指南

- **在线版 / 离线单文件**：直接访问 [在线网址](https://iamtigernet.github.io/TextPro/)，或下载 `TextPro-Web-Offline.html` 双击用浏览器打开即可。
- **Chrome / Edge 浏览器扩展**：解压 `TextPro-Extension-MV3.zip`，在浏览器地址栏打开 `chrome://extensions`（Edge 为 `edge://extensions`），开启右上角「开发者模式」→ 点击「加载已解压的扩展程序」选择解压目录即可。
- **Windows 11 便携版**：解压 `TextPro-Win11-x64.zip`，直接双击 `TextPro.exe` 运行，无需安装，不写注册表。
- **Android 版**：下载 `TextPro-Android-arm64.apk` 并在手机上允许安装未知来源应用后直接安装。

## 致谢与来源说明

- **原始程序与代码来源**：衷心感谢经典《TextPro 中文文本批处理程序》原作者（Gitee 开源仓库：[https://gitee.com/steven__xu/Textpro](https://gitee.com/steven__xu/Textpro)）。本项目在功能设计、文本批处理逻辑与交互理念上均深受原版 TextPro 6 的启发与滋养。
- **简繁增强词库来源**：感谢 **fengcuo** 整理的《Calibre 繁体转简体批处理-增强词组-规则变更-完全重制版 beta3.2》（`.csr` 规则库），显著提升了简繁互转的准确率与阅读流畅度。

## 问题反馈与开源协议

- 问题反馈与功能建议请提交至 [GitHub Issues](https://github.com/iamtigernet/TextPro/issues)。
- 本项目采用 **MIT License** 开源，欢迎学习、使用与二次开发。

## 历史版本保留（可随时访问）

| 版本 | 在线网页版 | GitHub Release 下载 | 说明 |
| :--- | :--- | :--- | :--- |
| **v2.0.0（最新）** | https://iamtigernet.github.io/TextPro/ | https://github.com/iamtigernet/TextPro/releases/tag/v2.0.0 | 全平台现代界面重构 + 移动浏览器自适应 + 流水线/悬浮TTS/深浅主题 |
| **v1.2.0（经典版）** | https://iamtigernet.github.io/TextPro/v1.2/ | https://github.com/iamtigernet/TextPro/releases/tag/v1.2.0 | 经典分栏界面 + Calibre 5059 条增强简繁词库 |
