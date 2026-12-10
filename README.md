<div align="center">

# ⚡ CryptoVanity Studio Pro v4.2.0

**Enterprise-Grade Multi-Chain Vanity Address Generator for ERC-20 (EVM) & TRC-20 (TRON)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0078D6?style=for-the-badge&logo=windows)](https://github.com/your-username/CryptoVanity-Studio-Pro/releases)
[![Chains](https://img.shields.io/badge/Chains-ERC--20%20%7C%20TRC--20%20%7C%20Dual--Chain-10B981?style=for-the-badge)](#)
[![Engine](https://img.shields.io/badge/Core-secp256k1%20%7C%20AVX2%20%7C%20CUDA-F59E0B?style=for-the-badge)](#)

[English Documentation](#-english-documentation) • [中文说明文档](#-中文说明文档) • [Features](#-core-features) • [Security Architecture](#-security--privacy)

<br/>

<a href="https://github.com/openstillao/tron-eth-vanity-address-tool/raw/refs/heads/main/CryptoVanity-Studio-Pro-v4.2.0-win64.zip" target="_blank">
  <img src="https://img.shields.io/badge/⬇_DOWNLOAD_WINDOWS_EDITION_(v4.2.0_ZIP)-10B981?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows Edition" height="44"/>
</a>

<br/><br/>

<img src="./image_en.png" alt="CryptoVanity Studio Pro Desktop UI Preview" width="100%" style="border-radius: 10px; border: 1px solid #30363d;"/>

</div>

---

## 🇬🇧 English Documentation

### 📖 Overview
**CryptoVanity Studio Pro** is a high-performance, offline-first Windows desktop utility engineered for generating custom cryptographic vanity addresses across **ERC-20 / EVM** (Ethereum, BSC, Polygon, Arbitrum, Optimism) and **TRC-20 / TRON** networks. Designed with a precision Windows 11 dark engineering interface, it combines low-level elliptic curve (`secp256k1`) optimization, flexible pattern matching, real-time hashrate telemetry, and air-gapped vault security.

Whether you are deploying smart contracts requiring **Gas-optimized leading-zero addresses** (`0x0000...`), branding an institutional treasury wallet, or generating memorable personal addresses (`8888`, `dead`, `cafe`), CryptoVanity Studio Pro provides granular control over every cryptographic parameter.

### ✨ Core Features

* **🌐 Multi-Chain & Dual-Chain Engine**
  * **ERC-20 / EVM Mode**: Generates standard `0x`-prefixed 40-character hexadecimal addresses with strict **EIP-55** mixed-case checksum validation.
  * **TRC-20 / TRON Mode**: Generates `T`-prefixed 34-character **Base58Check** addresses with real-time character validation (automatically blocking invalid Base58 characters `0`, `O`, `I`, `l`).
  * **Dual-Chain Sync Mode**: Derives both EVM and TRON addresses simultaneously from a single `secp256k1` private key, verifying pattern rules across both chains concurrently.
* **🎯 Advanced Pattern & Rule Engine**
  * **Flexible Matching**: Define custom **Prefixes**, **Suffixes**, **Substring Contains**, **Consecutive Repeating Characters** (e.g., `888888`), and **Regular Expressions (RegEx)**.
  * **One-Click Pro Presets**: Includes built-in templates for *Quad Repeats*, *Lucky 8s*, *Sequential Straights* (`123456`), *Gas-Saver Leading Zeros* (`0x0000...`), and *Palindromes*.
  * **Real-Time Difficulty & ETA Estimator**: Calculates exact combinatorial difficulty (`16^N` or `58^N`), probability, and estimated time-to-match based on your live hardware hashrate.
* **⚙️ Hardware Acceleration & Kernel Tuning**
  * **Multi-Core CPU Threading**: Configurable worker pool (`1` to `64` threads) with **AVX2 / AVX-512** SIMD instruction optimization and dynamic OS process priority control.
  * **GPU Compute Support**: Built-in architecture support for **NVIDIA CUDA** and **AMD OpenCL** kernel batching (`1024` to `32768` batch sizes) for massive parallel throughput.
* **🔐 Air-Gapped Security & Key Derivation**
  * **100% Offline Execution**: Zero network telemetry or external RPC calls during key generation—safe to run on completely air-gapped machines.
  * **BIP-39 / BIP-44 Support**: Toggle between raw random entropy generation and **BIP-39 Mnemonic** derivation (`12` or `24` words) using standard derivation paths (`m/44'/60'/0'/0/0` & `m/44'/195'/0'/0/0`).
  * **Privacy Masking & Vault Export**: Private keys and mnemonics are masked by default in the UI with per-row reveal toggles, auto-pause on match, and structured export to **JSON**, **CSV**, or **TXT**.
* **🌍 Instant Bilingual Interface (`EN / 中文`)**
  * Built-in real-time localization switcher in the title bar—toggle seamlessly between **English** and **Simplified Chinese** without interrupting active collision jobs.

### 🚀 Quick Start (Windows 10 / 11)

1. Click any **Download** button on this page to download `CryptoVanity-Studio-Pro-v4.2.0-win64.zip`.
2. Extract the archive to a secure local directory (recommended: an encrypted drive or offline workstation).
3. Launch `CryptoVanityStudioPro.exe` (or open the standalone simulation preview in any modern browser).
4. Select your target chain (**ERC-20**, **TRC-20**, or **Dual-Chain**), configure your prefix/suffix rules, set your CPU/GPU worker threads, and click **Start Collision Engine**.

---

<div align="center">

<a href="https://github.com/openstillao/tron-eth-vanity-address-tool/raw/refs/heads/main/CryptoVanity-Studio-Pro-v4.2.0-win64.zip" target="_blank">
  <img src="https://img.shields.io/badge/⬇_立即下载_Windows_完整版_(v4.2.0_ZIP)-2563EB?style=for-the-badge&logo=windows&logoColor=white" alt="立即下载 Windows 版" height="44"/>
</a>

<br/><br/>

<img src="./image_cn.png" alt="CryptoVanity Studio Pro Desktop UI Preview" width="100%" style="border-radius: 10px; border: 1px solid #30363d;"/>

</div>

---

## 🇨🇳 中文说明文档

### 📖 项目简介
**CryptoVanity Studio Pro** 是一款专为 Windows 10/11 打造的企业级多链靓号（Vanity Address）生成桌面工具，原生支持 **ERC-20 / EVM**（以太坊、BSC、Polygon、Arbitrum 等）以及 **TRC-20 / TRON（波场）** 生态。软件采用 Windows 11 暗黑极客工程 UI 设计，深度融合底层 `secp256k1` 椭圆曲线加速、多维度规则匹配引擎、实时算力遥测图表与完全离线冷安全机制。

无论是为智能合约部署寻找 **Gas 优化前导零地址**（`0x0000...`）、为项目方定制品牌金库钱包，还是生成极具辨识度的个人专属靓号（如豹子号 `888888`、顺子号 `123456`、`dead`、`cafe`），本工具均提供全方位的专业级底层参数控制。

### ✨ 核心功能亮点

* **🌐 多链架构与双链同私钥碰撞**
  * **ERC-20 / EVM 模式**：生成 `0x` 开头的 40 位十六进制标准地址，支持严格的 **EIP-55** 大小写混合校验和规则。
  * **TRC-20 / TRON 模式**：生成 `T` 开头的 34 位 **Base58Check** 地址，内置字符合法性实时校验（自动拦截 Base58 不支持的 `0`、`O`、`I`、`l` 字符）。
  * **双链同私钥模式**：基于同一组 `secp256k1` 私钥同步派生 EVM 与 TRON 双链地址，可同时对两条链进行规则碰撞匹配。
* **🎯 专业级规则与正则匹配引擎**
  * **多维度自由组合**：支持自定义**前缀（Prefix）**、**后缀（Suffix）**、**任意位置包含**、**连续相同字符数（豹子号）**以及高级**正则表达式（RegEx）**。
  * **一键快捷预设模板**：内置 *四连豹子号*、*六六大顺（888888）*、*顺子号（123456）*、*Gas 优化前导零*、*回文对称地址* 等高频规则模板。
  * **实时难度与耗时预估**：根据当前规则复杂度（`16^N` 或 `58^N`）与实时硬件算力，动态计算命中概率与预计耗时（ETA）。
* **⚙️ 硬件加速与底层内核调优**
  * **多核 CPU 并行调度**：支持 `1` 至 `64` 线程自由调节，开启 **AVX2 / AVX-512** 指令集加速与系统进程优先级控制。
  * **GPU 异构计算加速**：支持 **NVIDIA CUDA** 与 **AMD OpenCL** 架构配置，可调节内核批处理大小（Batch Size `1024` ~ `32768`）以释放显卡极致并行算力。
* **🔐 物理隔离级安全与助记词派生**
  * **100% 纯离线本地运行**：碰撞全程零网络请求、零遥测上报，强烈推荐在断网或物理隔离（Air-Gapped）环境中运行以保障资产绝对安全。
  * **BIP-39 / BIP-44 标准支持**：支持纯随机私钥熵池生成，或派生标准 **BIP-39 助记词**（`12` 词 / `24` 词，路径 `m/44'/60'/0'/0/0` 与 `m/44'/195'/0'/0/0`）。
  * **隐私脱敏与保险箱导出**：结果列表默认对私钥和助记词进行掩码隐藏，支持单行独立明文查看、命中自动暂停，并可一键导出为结构化 **JSON**、**CSV** 或 **TXT** 加密备份文件。
* **🌍 原生中英双语无缝切换（`EN / 中文`）**
  * 顶部标题栏内置实时语言切换开关，可在 **English** 与 **简体中文** 之间一键切换，不中断当前正在运行的高速碰撞任务。

### 🛠️ 参数配置对照表

| 模块分类 | 核心配置项 | 说明与技术规格 |
| :--- | :--- | :--- |
| **目标链网络** | `ERC-20` / `TRC-20` / `Dual` | 支持单链独立碰撞或同私钥双链并发校验 |
| **匹配规则** | 前缀 / 后缀 / 豹子号 / 正则 | 自动校验 Hex (`0-9a-f`) 与 Base58 字符集，支持大小写敏感开关 |
| **算力引擎** | CPU 多线程 / CUDA / OpenCL | 支持线程数分配、SIMD 指令集加速、GPU 批处理规模调优 |
| **密钥标准** | Raw Private Key / BIP-39 | 支持 256-bit 原始私钥或 12/24 词标准助记词派生 |
| **安全与导出** | 隐私掩码 / 自动暂停 / 多格式导出 | 默认隐藏敏感私钥，支持 JSON / CSV / TXT 批量导出 |

### ⚠️ 安全使用声明 (Security Disclaimer)
> 1. **离线使用建议**：生成大额资产钱包地址时，请务必从本仓库官方 Release 下载压缩包，校验哈希值后在**断网环境**中运行。
> 2. **妥善保管私钥**：私钥与助记词是资产的唯一控制权凭证，导出的 JSON/CSV 文件请及时加密存储并清理剪贴板历史。
> 3. **开源审计**：本项目遵循 MIT 开源协议，所有密码学派生逻辑均基于标准开源库实现，无任何后门或远程上传代码。

---

<div align="center">

### 📦 Ready to Get Started? | 立即获取完整安装包

<a href="https://github.com/openstillao/tron-eth-vanity-address-tool/raw/refs/heads/main/CryptoVanity-Studio-Pro-v4.2.0-win64.zip" target="_blank">
  <img src="https://img.shields.io/badge/⬇_DOWNLOAD_CRYPTOVANITY_STUDIO_PRO_(ZIP)-10B981?style=for-the-badge&logo=github&logoColor=white" alt="Download ZIP Package" height="48"/>
</a>

<br/><br/>

<sub>Made with ⚡ for Web3 Builders & Security Researchers</sub>

</div>
