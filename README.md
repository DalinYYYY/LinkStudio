# LinkStudio (DAPLink Studio)

> **一个探针，所有芯片；免写单片机协议，高速直连物理世界与任意 AI 模型。**

**LinkStudio (DAPLink Studio)** 是一款基于 Rust + Tauri 2 构建的现代化 Windows 嵌入式烧录、调试、免协议 SWD 波形采集与全平台 AI 协同上位机。

本仓库为 **LinkStudio** 的官方软件发布仓库（GitHub 与 Gitee 双平台同步），提供官方发行版下载、版本更新日志、使用指南与问题反馈（Issues）。

> **发布说明**：本软件以独立二进制形式免费提供个人、教学与工程研发使用，当前阶段**暂未公开源代码**，详细条款请参阅 [LICENSE](LICENSE)。

---

## 下载与快速上手

请根据网络环境任选其一镜像站下载最新版本：

| 镜像平台 | 发行版下载 | 问题反馈 | 推荐场景 |
|---|---|---|---|
| **GitHub** | [GitHub Releases](https://github.com/DalinYYYY/LinkStudio/releases) | [GitHub Issues](https://github.com/DalinYYYY/LinkStudio/issues) | 海外 / 全球访问 |
| **Gitee** | [Gitee Releases](https://gitee.com/daliny/LinkStudio/releases) | [Gitee Issues](https://gitee.com/daliny/LinkStudio/issues) | 国内高速下载 |

### 发行包说明
- **`DAPLink-Studio-<版本>.exe`**：Windows x64 单文件绿色便携版，内置图形界面与常用器件描述/烧录算法，**免安装、双击即用**。
- **`dls-mcp.exe`**（可选）：配套标准 MCP（stdio）服务器，内置 21 个硬件操控与数据采集工具，供 AI 编程工具直接调用。
- **`SHA256SUMS.txt`**：当次发布全部二进制文件的 SHA-256 校验值清单。

### 完整性校验（PowerShell）
下载后可在文件所在目录执行：
```powershell
Get-FileHash .\DAPLink-Studio-<版本>.exe -Algorithm SHA256
```
核对输出哈希与同版本 Release 中的 `SHA256SUMS.txt` 一致即可。

### 运行环境要求
- **操作系统**：Windows 10 / Windows 11（64 位 `x86_64`）
- **运行组件**：Microsoft Edge WebView2 Runtime（Windows 11 默认内置）
- **J-Link 可选依赖**：如需使用 SEGGER J-Link 探针，本机需已安装官方 J-Link 驱动软件包（软件启动时动态加载本机 `JLink_x64.dll`，不捆绑任何专有 DLL）

---

## 核心能力矩阵

### 1. 三探针统一原生引擎（免改系统驱动）
| 探针类型 | 支持规格 | 核心特点 |
|---|---|---|
| **DAPLink / CMSIS-DAP** | `v1 (HID)` / `v2 (WinUSB Bulk)` | 原生 USB 通信，支持合并块读与流水线高速录波，无需替换驱动 |
| **ST-Link 原生 USB** | `V2` / `V2-1` / `V3` | 直连原生协议，冷插拔/重启自动退出 DFU，免刷固件、免改驱动 |
| **SEGGER J-Link** | 全系列（动态加载官方 DLL） | 零捆绑动态调用本机 `JLink_x64.dll`，与 Keil / Ozone 共存 |

### 2. 免协议 SWD 物理世界 AI 数据采集工作台
- **DWARF 完整符号解析**：直接解析 `.axf` / `.elf` / `.map` 中的全局变量、文件/函数静态变量、完整结构体树、数组、位域与枚举。
- **零侵入高速录波**：无需在单片机中编写任何串口/通信协议，直接通过 SWD 合并块读高速采样目标 RAM 变量。
- **工程化波形与导出**：内置双光标实时示波器、统计指标与多格式导出，支持 `.dlsproj` 便携工程（自动打包携带 `.axf`/`.elf`）。

### 3. 全平台 AI 主动操控（4 种开放接入通道）
| 接入通道 | 适用平台与框架 | 说明 |
|---|---|---|
| **MCP 协议（stdio）** | Claude Desktop、Claude Code、Cursor、Windsurf、Antigravity、Cline、Trae、Cherry Studio | 配置配套 `dls-mcp.exe` 即可让 AI 自主完成探针发现、芯片识别、符号解析、高速录波与数据分析 |
| **本地 HTTP REST + OpenAPI 3.1** | Dify、Coze、n8n、LangChain、ChatGPT Actions、OpenWebUI、Python Agent | 内置 `GET /api/llms.txt` 与 `GET /api/openapi.json` 自发现端点，自动教会任意模型调用 |
| **通用 `SKILL.md` 技能导出** | Codex CLI、Gemini CLI、Aider 及任意支持 Skill/Prompt 的 Agent | 软件内「设置 → AI 接入与接口」一键导出 |
| **离线 AI 分析数据包** | DeepSeek、ChatGPT、Claude、豆包、通义千问等网页聊天 | 录波自动产出精简 `summary.md` + `samples.csv`，零配置直接上传分析 |

### 4. 全栈烧录、多通道终端、调试与产线
- **固件烧录与选项字节**：支持 HEX / BIN / ELF / UF2 固件，提供扇区级擦除、空白检查、多策略校验与选项字节（Option Bytes）读改写校验。
- **内置器件库与 CMSIS-Pack**：内置常用芯片描述与烧录算法，支持一键导入标准 `.pack` 文件扩展任意 Cortex-M 器件。
- **三通道实时终端**：在同一工作台查看 SEGGER RTT、USB CDC 串口与 SWO/ITM 实时日志。
- **在线读取与调试**：支持目标内存读取/固件比对、Cortex-M 寄存器快照、停机/继续/单步调试与反汇编查看。
- **产线批量烧录**：多探针夹具管理、序列号自动分配、批次良率监控与 CSV 报表导出。
- **多主题工程界面**：内置 5 套工程工具皮肤，支持浅色 / 深色 / 跟随系统切换与完整键盘快捷键。

---

## 安全与合规边界

- **免改系统驱动**：DAPLink 与 ST-Link 均采用纯原生 USB 协议实现，不劫持、不替换系统驱动。
- **零捆绑合规**：SEGGER J-Link 仅动态加载用户本机已安装的官方 `JLink_x64.dll`，分发包不含第三方专有二进制。
- **本地隐私边界**：本地 HTTP AI 接口默认关闭、强制仅绑定回环地址 `127.0.0.1`，并启用 32 位随机 Bearer Token 与独立写权限开关；导出诊断包自动抹除敏感 Token。

---

## 问题反馈与排障建议

如遇芯片适配、探针连接或数据采集问题，推荐按以下 2 步提交反馈：
1. 在软件左侧进入 **「关于」** 页面，点击 **「复制反馈模板」**（自动附带版本号、探针型号、芯片与链路参数）与 **「导出脱敏诊断包」**。
2. 前往 [GitHub Issues](https://github.com/DalinYYYY/LinkStudio/issues) 或 [Gitee Issues](https://gitee.com/daliny/LinkStudio/issues) 新建 Issue 并粘贴内容。

---

## 更新日志与许可

- 详细版本变更请参阅 [CHANGELOG.md](CHANGELOG.md)。
- 许可条款请参阅 [LICENSE](LICENSE)。
