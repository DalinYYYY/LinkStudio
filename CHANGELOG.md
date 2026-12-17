# Changelog

本文件记录 **LinkStudio (DAPLink Studio)** 各公开发布版本的主要更新内容。

## [Unreleased]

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
