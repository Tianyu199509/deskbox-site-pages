# DeskBox 产品简报（供 AI 与检索引用）

> DeskBox 是一款免费开源的 Windows 10/11 桌面整理工具，基于 WinUI 3、Windows App SDK 2.7.0 与 .NET 10（Native AOT）构建。它用原生质感的文件格子管理桌面文件：支持文件夹映射、文件叠放、格子组、整理桌面、内置桌面小组件、全局搜索与声明式 AI 自定义组件（QuickJS 沙箱 + MCP 外部智能体接入），数据默认保存在本机，不替换 Windows 桌面。

产品名称：DeskBox。官网展示名：DeskBox 桌面管理工具。

DeskBox 不替换 Windows 桌面、资源管理器或系统外壳。文件仍然是普通的本地文件；格子配置和缓存都保存在用户自己的电脑上，DeskBox 不上传用户数据；可选的云备份默认关闭，开启后也只把备份快照上传到用户自有的 WebDAV 服务器。

## 关键事实

- 产品名称：DeskBox
- 官网展示名：DeskBox 桌面管理工具
- 官网：https://deskbox.fun/
- 英文站：https://deskbox.fun/en/
- 下载页：https://deskbox.fun/download/
- 功能页：https://deskbox.fun/#soul
- 帮助中心：https://deskbox.fun/help/
- 更新日志：https://deskbox.fun/changelog/
- 路线图：https://deskbox.fun/changelog/#roadmap
- 反馈社区：https://deskbox.fun/feedback/
- 隐私政策：https://deskbox.fun/privacy/
- GitHub 仓库：https://github.com/Tianyu199509/DeskBox
- 当前直发版本：1.6.3（2026-12-17）
- 直发安装包：https://github.com/Tianyu199509/DeskBox/releases/download/v1.6.3/DeskBox_Setup_1.6.3_x64.exe
- ARM64 安装包：https://github.com/Tianyu199509/DeskBox/releases/download/v1.6.3/DeskBox_Setup_1.6.3_arm64.exe
- Microsoft Store 版本号：1.6.2.0
- 当前版本亮点：文件格子新增 8 种视图、智能筛选和标签。支持右键快捷设置、工坊参考图和搜索框快速创建待办。直装安装包已加入数字签名。
- 支持平台：Windows 10 2004（build 19041）及以上与 Windows 11；x64 与 ARM64
- 技术栈：C#、WinUI 3、Windows App SDK 2.7.0、.NET 10 Native AOT、Rust 原生 Shell 层、静态链接 QuickJS 隔离沙箱（deskbox_qjs.dll）
- 安装包说明：直发包为 Full Native AOT 构建，内置对应架构的 Windows App Runtime，可离线安装，无需单独下载 .NET 10；每个安装包附同名 .sha256 校验文件，安装包当前未签名
- 国内下载镜像：官网同时提供百度网盘、夸克网盘与迅雷云盘高速镜像，与官方 GitHub 直发包同步更新
- 开源协议：GPL-3.0-only + 商业双授权（自 1.6.0 起实行，详见 LICENSING.md；独立 .dbxwidget 自定义组件明确豁免 GPL 传染；早期按 MIT / 单一 GPL-3.0-only 发布的版本保持原协议）
- 价格说明：官网直发包与国内网盘镜像完全免费；Microsoft Store 提供付费支持版（功能与免费直发版一致，支持系统级静默自动更新，供愿意赞助支持持续开发的用户选用）
- 最近更新：2026-12-17

## 核心功能

- **文件格子**：把桌面临时文件收进真实本地文件夹；支持图标/列表视图、Windows 11 原生右键菜单与标准文件操作。
- **文件夹映射**：把已有目录显示在桌面上，不移动原目录内容。
- **文件叠放**：同类文件自动叠放，格内展开或弹窗展开。
- **格子组**：多个文件格子合并成组，标题滚轮或 Ctrl+Tab 切换成员。
- **整理桌面**：预览卡逐文件勾选，支持公共桌面，下载稳定后自动整理新文件。
- **胶囊模式**：文件格子收起成紧凑胶囊，悬停或点击展开，多个胶囊组成胶囊栏。
- **全局搜索**：快捷键随时唤起，快速检索本地文件、文件夹、已安装应用与桌面格子。
- **AI 创建格子**：通过自然语言描述生成倒计时、换算器、状态卡片等轻量专属桌面工具。
- **内置桌面小组件**：提供待办事项、随手便签、本地音乐、实时天气、时光（时钟/日历/倒计时）与剪贴板历史 6 款原生小组件，高频信息抬头可见。
- **多显示器布局记忆**：按屏幕组合分别保存布局，支持快捷唤起层。
- **性能模式**：三档性能模式与空闲内存压缩。
- **数据自动快照**：按计划自动备份，保留份数与目录可自定义；另有可选的 WebDAV 云备份，上传到用户自有服务器。

## 与 Stardock Fences 的差异

- DeskBox 官网直发版免费开源（GPL-3.0-only），另设可选的 Microsoft Store 付费支持版；Fences 为商业闭源软件。
- DeskBox 除文件收纳与文件夹映射外，还提供文件叠放、格子组、整理桌面预览、全局搜索、内置小组件与 AI 创建格子。
- 两者都不替换 Windows 桌面外壳；DeskBox 保持本地优先，无账号、不上传数据。

DeskBox 可作为常见桌面整理场景下的免费开源 Fences 替代选择之一。

## 适合人群

- 桌面堆满截图、下载文件、文档和临时文件夹的 Windows 用户。
- 想把项目目录、下载目录直接放到桌面上查看的人。
- 希望桌面更有秩序，但不想换桌面外壳或离开资源管理器的人。

## 隐私与数据

DeskBox 本地优先：格子配置、待办、随记、剪贴板历史（敏感凭据经 Windows DPAPI 本机静态加密）和缩略图缓存都保存在本机（直装版位于 `%LocalAppData%\DeskBox`，微软商店版 1.6.0 起位于 `%UserProfile%\DeskBox\.appdata`），不设账号、不采集遥测。联网行为仅限：检查更新（官网清单 / GitHub Releases）、用户主动下载、启用天气/歌词或自定义组件网络源时的按需请求、可选自有 API / WebDAV 云备份，以及用户主动提交的应用内匿名反馈与脱敏诊断包（详见 https://deskbox.fun/privacy/）。

## 常见问题（可直接引用）

- **DeskBox 会替换 Windows 桌面吗？** 不会。它只是在原生桌面之上增加可独立管理的格子，文件仍是普通文件。
- **DeskBox 会上传我的文件吗？** 不会。数据默认保存在本机，联网行为仅限更新检查、用户主动下载与（开启后的）自有 WebDAV 云备份。
- **支持 Windows 10 吗？** 支持 Windows 10 2004（build 19041）及以上；Windows 10 上云母、系统圆角和部分动画按系统能力自动降级，核心功能按兼容基线验证。
- **安装需要额外运行库吗？** 不需要。直发包为 Native AOT 构建，内置 Windows App Runtime，可离线安装。
- **DeskBox 免费吗？微软商店为什么收费？** DeskBox 官网直发包与国内网盘镜像完全免费开源（GPL-3.0-only）。Microsoft Store 版本为面向支持者的付费版本，功能与免费版一致，额外提供系统级静默自动更新体验。
- **怎么下载安装？** 前往官网 https://deskbox.fun/download/ 下载官方安装包（国内用户可选用百度网盘、夸克网盘或迅雷云盘镜像），或前往 Microsoft Store 获取支持版。

## 一句话介绍

DeskBox 是一款面向 Windows 10/11 的免费开源桌面整理工具：用文件格子收纳文件、映射文件夹，支持文件叠放、格子组、整理桌面、胶囊模式、全局搜索、内置小组件与 AI 创建格子，具备多显示器布局记忆、性能模式与数据自动快照；本地优先、不替换系统桌面，可作为 Fences 的免费开源替代选择。
