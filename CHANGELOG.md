# Changelog

本文件记录 **LinkStudio (DAPLink Studio)** 各公开发布版本的主要更新内容。

## [Unreleased]

## [v0.3.4] - 2026-12-31

- **新增软件内自动检查更新与顶栏提醒**：启动时静默检测最新正式版本，有新版本时在顶栏右上角、状态栏与关于页给出明显提醒，无需手动翻找发布页。
- **支持 Gitee / GitHub 双源流式下载与 SHA-256 校验**：国内网络默认优先走 Gitee 镜像高速下载并支持失败自动回退，内置进度展示、随时取消与完整性自动校验。
- **支持一键平滑重启升级与灵活偏好设置**：校验通过后可一键退出旧版并拉起新版本，同时支持在「设置 → 更新与诊断」或更新弹窗中配置自动检查、镜像源及跳过指定版本。

## [v0.3.3] - 2026-12-31

- **修复 GD32 系列芯片识别**：按 ARM 内核架构精准区分 GD32F3x0（如 GD32F330K8，Cortex-M4）与 STM32F103（Cortex-M3），不再将 GD32F330 误识别为 STM32F103C8，并新增 GD32E23x（Cortex-M23）与 GD32F30x 自动识别。
- **新增读保护一键解锁与自动解锁**：支持直接通过 SWD 解锁 `FMC_KEY` / `FMC_OBKEY`（含 GD32E23x/F3x0/F10x/F30x/F4xx 及 STM32 全系）解除 Level 1 读保护并触发整片擦除，无需依赖 `_OB.FLM` 算法；烧录前自动检测读保护，支持弹窗一键解锁重烧或在高级选项中开启「遇读保护自动解锁」。
- **新增外设寄存器树实时刷新**：在线调试「SVD 外设」页在保留手动刷新按钮的基础上，新增可调周期（250ms–2s）的实时刷新开关，自动高亮数值变化的前后对比与跳变位域。
- **增强数据采集与 IDE 协同体验**：数据采集支持指针变量实时解引用与结构体展开，优化多探针连接与嵌入式 IDE 插件协同模式。

## [v0.2.39] - 2026-12-23

### 核心更新（对比 v0.2.37，含 v0.2.38 – v0.2.39）

#### 1. CMSIS-DAP v1 兼容性与 `E-1004` 修复
- **修复复合型 DAP v1 探针报 `E-1004` 问题**：枚举阶段新增非侵入式 USB 端点核验，仅将同时具备 Bulk OUT / IN 端点对的 `0xFF` 接口识别为 CMSIS-DAP v2（不再把 ARM DAPLink v1 `0D28:0204` 等设备的 WebUSB / 无端点接口误判为 Bulk 并排在 HID 之前）；打开 Bulk 返回不支持时自动回退至同设备 HID 接口
- **增强精简版 DAP v1 固件容错与可诊断性**：`HwNReset` 遇不支持 `DAP_SWJ_Pins` 的 DAP v1 固件自动回退至 `SYSRESETREQ`；SWO 启动前主动检测探针 `SWO_UART / SWO_MANCHESTER` 能力并给出明确提示；若小众固件返回 `0xFF`，`E-1004` 错误详情直接标出具体不支持的命令名称

#### 2. 小 RAM 单片机烧录算法减负与 FLM/PDSC 解析修复
- **修复 2–8 KiB 小 RAM 芯片 `E-3011` 空间不足**：移除目标 RAM 中白占 4,256 字节的只读 `DevDscr` 结构，支持 `1024 B → 512 B → 256 B` 分级栈自适应，彻底打通 `MM32SPIN0230`（4 KiB SRAM）等小内存 Cortex-M0 芯片烧录，同时兼顾 STM32H7 等大栈算法
- **完善 FLM 加载与 PDSC 芯片描述解析**：补全 `PrgData (SHT_NOBITS)` / `.bss` 段零初始化与 `STT_NOTYPE` 入口符号识别；修复 39 款 1 MiB 非连续双 Bank `STM32H7` 误报 512 KiB 容量问题；修复默认算法误选 IAR `.flash` / OPT / OTP、RAM 区域误含 ROM/CCMRAM 及 Linux 下 Pack 路径分隔符兼容问题
- **加固烧录引擎与选项字节**：离线预检即校验算法 RAM 占用；Cortex-M7/M55/M85 检测到 L1 I/D-Cache 开启时先复位暂停再加载算法；页写入与校验严格按算法页大小对齐分片，并动态放宽大容量整片擦除/编程超时；修复 `APM32F4` 选项字节写入、`PY32F0xx` 选项字节校验及 `STM32G4` `OBL_LAUNCH` 复位后 30 秒卡顿

#### 3. SWD 协议恢复、Cortex-M 复位与三探针底层加固
- **修复 SWD `STICKYERR` 锁死与奇偶错误误解析**：遇到 `Ack::Fault` 或协议/奇偶校验错误（`0x08` / `0x09`）自动写 `ABORT` 清除 Sticky 标志并丢弃脏数据，避免后续读写全链路失效
- **修复烧录后复位顺序与时序**：杜绝在 `PC` 仍指向 SRAM `BKPT #0` 时先解除调试连接；补齐硬件复位与 `Under-Reset` 宿主机保持/稳定延时；严格按 ARM 规范分开清除 `C_MASKINTS` 与 `C_HALT`，修复 `VectReset`、停在复位向量（`Halt`）与批量寄存器读写限制
- **修复 ST-Link / J-Link 跨 1 KiB 页回绕与芯片识别**：直接内存读写按 1 KiB（`0x400`）AHB-AP TAR 边界自动分块（解决 Cortex-M0/M0+ 跨页静默覆盖）；补全 Lockup 态 HardFault 寄存器读取与 Cortex-M0+（如 STM32G0）`0xF000_0000` ROM Table 识别

#### 4. 桌面端稳定性、多镜像校验与产线并行优化
- **消除探针死锁与产线并行竞争**：烧录与产线并行工作线程加入 RAII 守卫与异常捕获，杜绝异常退出导致探针永久忙碌；产线并行烧录纳入全局探针互斥与离线预检，且严格以全部成功判定合格（中止/部分成功不再误记为通过）；烧录、擦除、校验与选项字节操作前统一释放采集、RTT、SWO 与 GDB 通道
- **优化报错体验与交互一致性**：报错提示自动去重，切换芯片/编辑镜像即时清空旧状态；离线预检错误优先呈现且不再对 `E-3011` 等非链路错误误弹「降频 / Under-Reset 重试」；降频重试采用单次覆盖不改写用户配置；支持多镜像独立校验、「仅擦用到扇区」切换实时重算计划，修复产线切页时定时器与音频资源残留

### 发布附件
- **`LinkStudio-0.2.39.exe`**：Windows x64 单文件绿色便携版（免安装、双击即用）
- **`LinkStudio-0.2.39-x86_64.AppImage`**：Linux x86_64 单文件免安装桌面版（`chmod +x` 后直接运行，支持 `--udev-rules` 一键导出 USB 探针权限规则）
- **`LinkStudio-0.2.39-linux-x86_64`**：Linux x86_64 纯单体 ELF 可执行文件（无 FUSE 依赖，适合极简桌面 / WSLg 环境）
- **`dls-mcp.exe`**：Windows x64 配套标准 MCP (stdio) 服务器（内置 21 个硬件操控与数据采集工具，已同步本次 DAP v1 / SWD / FLM 底层修复）
- **`SHA256SUMS.txt`**：全部二进制附件的 SHA-256 完整性校验清单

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
