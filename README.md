<p align="center">
  <img src="assets/banner.jpg" alt="LinkStudio 嵌入式全能烧录调试工具" width="100%" />
</p>

# LinkStudio

> **一个探针，所有芯片；免改单片机固件，10 路 `float` 13.8 kHz+ 高速直采并直连任意 AI 模型。**

**LinkStudio**（原 DAPLink Studio）是一款基于 **Rust + Tauri 2** 构建的现代化 **Windows / Linux x86_64** 嵌入式全能烧录、三合一终端、在线调试、免协议 SWD 波形采集与全平台 AI 协同上位机。

本仓库为 **LinkStudio** 的官方软件发布仓库（GitHub 与 Gitee 双平台同步），提供官方发行版下载、版本更新日志、界面实拍与问题反馈（Issues）。

> **发布说明**：本软件以 Windows 单文件绿色版（`.exe`）及 Linux x86_64 单体程序（`.AppImage` / 原生 ELF）形式免费提供个人、教学与工程研发使用，当前阶段**暂未公开源代码**，详细条款请参阅 [LICENSE](LICENSE)。

---

## 下载与快速上手

请根据网络环境任选其一镜像站下载最新版本：

| 镜像平台 | 发行版下载 | 问题反馈 | 推荐场景 |
|---|---|---|---|
| **GitHub** | [GitHub Releases](https://github.com/DalinYYYY/LinkStudio/releases) | [GitHub Issues](https://github.com/DalinYYYY/LinkStudio/issues) | 海外 / 全球访问 |
| **Gitee** | [Gitee Releases](https://gitee.com/daliny/LinkStudio/releases) | [Gitee Issues](https://gitee.com/daliny/LinkStudio/issues) | 国内高速下载 |

### 发行包说明
- **`LinkStudio-<版本>.exe`**：Windows x64 单文件绿色便携版，内置图形界面与常用器件描述/烧录算法，**免安装、双击即用**。
- **`LinkStudio-<版本>-x86_64.AppImage`**：Linux x86_64 单体免安装桌面版（内置 Type-2 静态 FUSE3 运行时与 `--udev-rules` USB 权限规则导出），`chmod +x` 后直接运行。
- **`LinkStudio-<版本>-linux-x86_64`**：Linux x86_64 纯单体 ELF 可执行文件，零 FUSE 依赖，适合极简桌面 / WSLg 环境直接运行。
- **`dls-mcp.exe`**（可选）：Windows 配套标准 MCP（stdio）服务器，内置 21 个硬件操控与数据采集工具，供 AI 编程工具直接调用。
- **`SHA256SUMS.txt`**：当次发布全部二进制文件的 SHA-256 校验值清单。

### 完整性校验
- **Windows（PowerShell）**：
  ```powershell
  Get-FileHash .\LinkStudio-<版本>.exe -Algorithm SHA256
  ```
- **Linux（Bash）**：
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  ```
核对输出哈希与同版本 Release 中的 `SHA256SUMS.txt` 一致即可。

### 运行环境要求
- **Windows**：Windows 10 / Windows 11（64 位 `x86_64`），需 Microsoft Edge WebView2 Runtime（Win11 默认内置）；J-Link 需已安装官方软件包（动态加载本机 `JLink_x64.dll`）。
- **Linux**：Ubuntu 22.04 / 24.04、Debian 12+、Fedora 36+、Arch 等主流 x86_64 桌面发行版（`GLIBC >= 2.34`，需系统具备 `libwebkit2gtk-4.1` / `gtk3`）；J-Link 动态加载本机 `libjlinkarm.so`（不捆绑任何专有库）。首次使用可一行导出并安装免 `sudo` 访问 USB 探针的 udev 规则：
  ```bash
  chmod +x LinkStudio-<版本>-x86_64.AppImage
  ./LinkStudio-<版本>-x86_64.AppImage --udev-rules | sudo tee /etc/udev/rules.d/99-linkstudio-probes.rules >/dev/null
  sudo udevadm control --reload-rules && sudo udevadm trigger
  ```

---

## 真机实测界面一览

### 1. 免改固件 10 路 `float` · 13.8 kHz+ SWD 实时数据采集
直接载入工程 `.axf` / `.elf` 解析完整 DWARF 结构体与数组树，无需在单片机中编写任何通信协议；实测 `STM32G474` 12 MHz SWD 下 **10 个 `float` 通道并发采样可达 13,859 Hz+**，支持 3 锚点固件指纹校验、条件触发/预触发、双光标 A/B 测距、离线复盘与 6 种格式导出。

![LinkStudio 10 路 float 13.8kHz 实时数据采集](assets/ui-capture.png)

### 2. 多镜像双 Bank 真机烧录 & 中文选项字节
支持 `Boot + APP + OTA + EEPROM` 多镜像组合烧录、256 真实页双 Bank 扇区可视化、文件变更自动烧录与逐位中文选项字节对比（反码自动同步防锁片）。

![LinkStudio 四镜像双 Bank 真实扇区烧录](assets/ui-flash.png)

### 3. 在线调试与自动匹配 CMSIS-SVD 外设寄存器
自动匹配对应芯片 Pack 内的 `.svd` 外设寄存器树（如 `STM32G474.svd` 83 个外设位域），提供无分页虚拟滚动内存浏览、扇区一键跳转、固件比对与内置 GDB RSP Server。

![LinkStudio SVD 外设寄存器与在线调试](assets/ui-debug-svd.png)

### 4. 四通道原生 AI 接入真实硬件
内置 `dls-mcp.exe`（21 个 MCP 工具）、仅绑回环 `127.0.0.1` 的本地 HTTP OpenAPI 3.1 + `/api/llms.txt`、通用 `SKILL.md` 导出与离线 AI 分析数据包，让 Claude / Cursor / Trae 或网页大模型直接连板录波查异常。

![LinkStudio 四通道 AI 接入与本地接口](assets/ui-ai-mcp.png)

### 5. 芯片支持库 & 官方芯片手册一键直达
内置多厂商芯片目录与 38 套标准 CMSIS-Pack 索引（2,954+ 器件），自动解析 PDSC 文档链接，在顶栏和详情页均可一键直达官方 Data Sheet 与 Reference Manual，并直观展示 FLM 算法能力矩阵。

![LinkStudio 芯片支持与官方手册直达](assets/ui-library-docs.png)

### 6. 20 套精调暗亮双态主题（共 40 种视觉方案）
内置 `Okibi / Akari`、`Clay`、`Cupertino`、`Onyx`、`Tokyo Night`、`Nord`、`Catppuccin`、`Gruvbox`、`Blueprint`、`Phosphor`（示波器绿/琥珀）等 20 套工程主题，顶部随时一键切换浅色/深色模式。

![LinkStudio 20 套暗亮主题风格面板](assets/ui-themes.png)

---

## 核心能力矩阵

### 1. 三探针统一原生引擎（免改系统驱动）
| 探针类型 | 支持规格 | 核心特点 |
|---|---|---|
| **DAPLink / CMSIS-DAP** | `v1 (HID)` / `v2 (WinUSB Bulk)` | 原生 USB 通信，支持合并块读与流水线高速录波，无需替换驱动 |
| **ST-Link 原生 USB** | `V2` / `V2-1` / `V3` | 直连原生协议，冷插拔/重启自动退出 DFU，免刷固件、免改驱动 |
| **SEGGER J-Link** | 全系列（动态加载官方 DLL） | 零捆绑动态调用本机 `JLink_x64.dll`，与 Keil / Ozone 共存 |

### 2. 免协议 SWD 数据采集工作台
- **DWARF 完整符号解析**：直接解析 `.axf` / `.elf` / `.map` 中的全局变量、静态变量、完整结构体树、数组、位域与枚举。
- **零侵入多通道高速录波**：无需修改目标固件，直接通过 SWD 流水线合并块读高速采样 RAM（实测 `STM32G474` 10 路 `float` 并发 `13.8 kHz+`）。
- **防错与工程化复盘**：3 锚点固件指纹校验防止版本错位，内置条件触发/预触发、实时打标、双光标 A/B 测距、自动归档离线回放与 CSV / JSONL 等 6 种格式导出，支持 `.dlsproj` 便携工程。

### 3. 全平台 AI 主动操控（4 种开放接入通道）
| 接入通道 | 适用平台与框架 | 说明 |
|---|---|---|
| **MCP 协议（stdio）** | Claude Desktop、Claude Code、Cursor、Windsurf、Antigravity、Cline、Trae、Cherry Studio | 配置配套 `dls-mcp.exe`（21 个原生工具），自主完成探针发现、芯片识别、符号解析、高速录波与数据分析 |
| **本地 HTTP REST + OpenAPI 3.1** | Dify、Coze、n8n、LangChain、ChatGPT Actions、OpenWebUI、Python Agent | 内置 `GET /api/llms.txt` 与 `GET /api/openapi.json` 自发现端点，自动教会任意模型调用 |
| **通用 `SKILL.md` 技能导出** | Codex CLI、Gemini CLI、Aider 及任意支持 Skill/Prompt 的 Agent | 软件内「设置 → AI 接入与接口」一键导出 |
| **离线 AI 分析数据包** | DeepSeek、ChatGPT、Claude、豆包、通义千问等网页聊天 | 录波自动产出精简 `summary.md` + `samples.csv`，零配置直接上传分析 |

### 4. 全栈烧录、三合一终端、调试与产线
- **固件烧录与选项字节**：支持 HEX / BIN / ELF / UF2 多镜像同烧，扇区级精确擦除、双 Bank 可视化、独立校验与逐位中文选项字节配置。
- **三合一实时终端**：在同一工作台并发使用 SEGGER RTT、USB CDC 高速串口与 SWO/ITM，内置实时波形与 TCP 转发兼容 VOFA+。
- **产线批量烧录**：支持单板「插板即烧（自动检测 + 蜂鸣提示）」与多探针 16 夹具真并行批烧，支持递增/扫码 SN 自动注入 Flash 与实时良率统计。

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
