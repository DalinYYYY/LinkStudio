# Changelog

本文件记录 **LinkStudio (DAPLink Studio)** 各公开发布版本的主要更新内容。

## [Unreleased]

## [v0.2.37] - 2026-12-21

### 核心更新（v0.2.37）
- **新增 Linux x86_64 原生单体程序支持**：正式发布免安装单文件 **`LinkStudio-0.2.37-x86_64.AppImage`**（采用官方 Type-2 静态 FUSE3 运行时，兼容 Ubuntu 22.04/24.04、Debian 12+、Fedora、Arch 等主流发行版，内置 `.desktop`、图标及 `--udev-rules` 免 `sudo` USB 权限规则导出）与零 FUSE 依赖纯单体 ELF **`LinkStudio-0.2.37-linux-x86_64`**；完整打通 Linux 下 DAPLink（HID 静态 hidraw + Bulk）、ST-Link 原生 USB、SEGGER J-Link（POSIX `dlopen` 动态加载本机 `libjlinkarm.so`）及 XDG 规范配置目录
- **修复 SEGGER / J-Link RTT 多通道（虚拟终端）无法区分问题**：在共享后端 `dls-rtt` 新增标准 `VirtualTerminalDemux` 状态机，完整解析 0 号上行缓冲中 `SEGGER_RTT_SetTerminal(0..15)` / `SEGGER_RTT_TerminalOut` 写入的 `0xFF + '0'..'9'|'A'..'F'` 切换控制序列；彻底消除日志正文开头的 `0`~`3` 乱码前缀，自动按 `T0`–`T15` 分色标注并在终端页与底部终端坞提供「全终端 / T0 / T1 / …」一键筛选，各虚拟终端独立行缓冲且断连后仍支持筛选历史日志
- **升级 RTT 多物理上行缓冲与流式中文解码**：单次控制块刷新并发轮询全部已启用物理上行缓冲（全通道模式自动避开 `SysView` 缓冲，JustFloat 波形与 VOFA+ TCP 转发严格保持未修改原始字节流）；连接时自动从目标内存解析真实通道名 `sName`（修复 `CH0:CH0` 与未启用空槽位显示），新增流式 UTF-8 边界解码防止跨轮询拆包出现中文乱码，分屏视图同步支持 ANSI 彩色渲染；CLI 与 `dls-mcp` 同步复用同一套虚拟终端分流器

### 发布附件
- **`LinkStudio-0.2.37.exe`**：Windows x64 单文件绿色便携版（免安装、双击即用）
- **`LinkStudio-0.2.37-x86_64.AppImage`**：Linux x86_64 单文件免安装桌面版（`chmod +x` 后直接运行，支持 `--udev-rules` 一键导出 USB 探针权限规则）
- **`LinkStudio-0.2.37-linux-x86_64`**：Linux x86_64 纯单体 ELF 可执行文件（无 FUSE 依赖，适合极简桌面 / WSLg 环境）
- **`dls-mcp.exe`**：Windows x64 配套标准 MCP (stdio) 服务器（内置 21 个硬件操控与数据采集工具，已同步 RTT 虚拟终端分流）
- **`SHA256SUMS.txt`**：全部二进制附件的 SHA-256 完整性校验清单

## [v0.2.36] - 2026-12-18

### 核心更新（v0.2.31 – v0.2.36）
- **正式统一品牌名 `LinkStudio`**：Windows 绿色单文件安装包更名为 `LinkStudio-<版本>.exe`，同步更新窗口标识、关于页、设置中心与命令面板
- **新增 20 套精调暗亮双态主题（共 40 种视觉方案）**：内置 `Okibi / Akari`、`Clay`、`Cupertino`、`Onyx`、`Tokyo Night`、`Nord`、`Catppuccin`、`Gruvbox`、`One Dark`、`Dracula`、`Blueprint`、`Solarized`、`Phosphor`（示波器绿/琥珀）、`Classic 95`、`High Contrast` 等 20 套主题，支持顶部主题菜单与 `Ctrl+K` 命令面板实时无闪烁切换
- **数据采集与实时示波器升级**：优化 `CaptureScope` 与工作台交互，增强 3 锚点固件指纹校验、条件触发/预触发、双光标 A/B 测距与 6 种格式导出（实测 `STM32G474` 12 MHz SWD 下 10 路 `float` 通道并发可达 13.8 kHz+）
- **烧录与产线工作台优化**：完善实时烧录速率曲线、多阶段进度细节与产线「插板即烧 / 16 夹具真并行」界面体验
- **仓库主页与真机截图焕新**：发布仓首页新增高清产品横幅与 6 张真机 `v0.2.36` 实测界面截图（数据采集、双 Bank 烧录、SVD 外设调试、AI 接入、芯片手册与 20 主题面板）

### 发布附件
- **`LinkStudio-0.2.36.exe`**：Windows x64 单文件绿色便携版（免安装、双击即用）
- **`dls-mcp.exe`**：配套标准 MCP (stdio) 服务器（内置 21 个硬件操控与数据采集工具）
- **`SHA256SUMS.txt`**：全部二进制附件的 SHA-256 完整性校验清单

## [v0.2.30] - 2026-12-17

### 首个公开发行版亮点
- **双平台官方发布仓上线**：同步启用 GitHub (`DalinYYYY/LinkStudio`) 与 Gitee (`daliny/LinkStudio`) 官方发布仓库，软件内「关于」页同步更新双镜像主页、发行版下载、Issue 反馈入口与免费使用许可声明
- **三探针统一原生引擎**：同时支持 DAPLink (CMSIS-DAP v1/v2)、ST-Link 原生 USB (V2 / V2-1 / V3) 与 SEGGER J-Link（零捆绑动态加载本机 `JLink_x64.dll`），免改系统驱动
- **免协议 SWD AI 采集与全平台接入**：支持 DWARF 结构体树解析、合并块读高速录波、双光标示波器、`.dlsproj` 便携工程，并提供 MCP（`dls-mcp.exe`）、本地 HTTP OpenAPI 3.1 / `/api/llms.txt`、`SKILL.md` 导出与离线 AI 数据包四种接入方式
- **发布附件**：提供 Windows x64 单文件绿色版 `DAPLink-Studio-0.2.30.exe`、配套 MCP 服务器 `dls-mcp.exe` 及 `SHA256SUMS.txt` 完整性校验清单

## [v0.2.29]

- 左侧导航底部精简为对称三项「关于 / 设置 / 折叠」，移除多余器件计数文字并独立呈现可视化「关于」页面
- 保留「选项字节」于固件烧录页常用操作下方、「快捷键」于设置中心，交互动线更清爽

## [v0.2.27]

- 打通全平台 AI 主动操控与采集：本地 HTTP 接口新增 `/api/llms.txt`、`/api/openapi.json`（OpenAPI 3.1.0）、符号解析与主动录波切片接口，支持一键导出通用 `SKILL.md`
- 新增 `.dlsproj` 便携工程打包规范与 Python / Keil Post-Build / CMake 生成模板

## [v0.2.24 - v0.2.26]

- 攻克 ST-Link V2 冷插拔 / 重启 `MODE_DFU` 端点 STALL、二进制串号归一化与并发探测租约隔离
- 过滤非调试类 USB HID 设备，提升多外设桌面环境的探针识别稳定性

## [v0.2.23]

- 统一 DAPLink（CMSIS-DAP v1/v2）、ST-Link 原生 USB 与 SEGGER J-Link（动态加载本机 `JLink_x64.dll`）三探针引擎

## [v0.2.19 - v0.2.22]

- 推出免协议 SWD 高速 AI 数据采集工作台：支持 DWARF 完整结构体树解析、合并块读、双光标示波器、多格式导出与便携工程自动携带 `.axf`/`.elf`
