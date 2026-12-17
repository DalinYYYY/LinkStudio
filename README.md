# LinkStudio

> **LinkStudio (DAPLink Studio)** —— 通用 DAPLink / CMSIS-DAP 烧录、调试与产线工具上位机

本仓库为 **LinkStudio** 的官方软件发布仓库，用于提供：
- 官方桌面端 / 配套工具安装包下载（Releases）
- 版本更新日志（[CHANGELOG.md](CHANGELOG.md)）
- 使用说明与问题反馈（Issues）

> **说明**：本项目当前以二进制形式发布，暂未公开源代码。

---

## 下载与安装

请根据网络环境选择任意镜像站下载最新版本：

- **GitHub Releases**：<https://github.com/DalinYYYY/LinkStudio/releases>
- **Gitee Releases（国内高速）**：<https://gitee.com/daliny/LinkStudio/releases>

### 安装与运行
1. 下载对应版本的 `DAPLink-Studio-<版本>.exe`（单文件便携版，无需安装，可直接双击运行）。
2. 如需校验文件完整性，可在下载目录打开 PowerShell 执行：
   ```powershell
   Get-FileHash .\DAPLink-Studio-<版本>.exe -Algorithm SHA256
   ```
   将输出结果与同版本 Release 中的 `SHA256SUMS.txt` 核对一致即可。

### 系统要求
- **操作系统**：Windows 10 / Windows 11（64 位 `x86_64`）
- **运行组件**：Microsoft Edge WebView2 Runtime（Windows 11 默认内置）

---

## 核心功能

- **高速固件烧录**：支持 CMSIS-DAP v1 (HID) 与 v2 (WinUSB Bulk)，兼容 HEX / BIN / ELF / UF2 固件，提供扇区级擦除、空白检查与多策略校验。
- **器件库与 CMSIS-Pack 支持**：内置常用芯片描述与烧录算法，支持直接导入标准 `.pack` 文件及选项字节（Option Bytes）读取与烧写。
- **实时多通道终端**：在同一界面查看 SEGGER RTT、USB CDC 串口与 SWO/ITM 实时日志。
- **内存读取与基础调试**：支持目标内存读写对比、寄存器快照、停机/继续/单步调试与反汇编查看。
- **产线批量烧录**：支持多探针夹具管理、序列号自动递增、批次状态监控与 CSV 烧录报表导出。
- **故障诊断导出**：支持一键导出脱敏诊断信息，便于快速定位连接或烧录问题。

---

## 问题反馈与建议

如在使用过程中遇到问题或有功能建议，欢迎在 [Issues](../../issues) 中提交反馈，并尽量附上：
1. LinkStudio 版本号（例如 `v0.2.29`）
2. 使用的调试器型号（如 CMSIS-DAP v1/v2、ST-Link 等）与目标芯片型号
3. 问题复现步骤、截图或软件导出的诊断文本

---

## 更新日志与许可

- 版本变更记录请参阅 [CHANGELOG.md](CHANGELOG.md)。
- 许可条款请参阅 [LICENSE](LICENSE)。
