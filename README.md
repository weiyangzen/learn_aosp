# learn_aosp

[![协议：MITNC-1.0](https://img.shields.io/badge/%E5%8D%8F%E8%AE%AE-MITNC--1.0%20%28MIT%20No%20Claude%29-crimson.svg)](LICENSE)
[![核心清单：60 仓库](https://img.shields.io/badge/%E6%A0%B8%E5%BF%83%E6%B8%85%E5%8D%95-60%20%E4%B8%AA%E6%BA%90%E7%A0%81%E4%BB%93-blue.svg)](Docs/source_fetch_manifest.tsv)
[![覆盖策略：纯源码去二进制](https://img.shields.io/badge/%E8%A6%86%E7%9B%96%E7%AD%96%E7%95%A5-Manifest%20%E9%A9%B1%E5%8A%A8%20%2B%20%E7%BA%AF%E6%BA%90%E7%A0%81-brightgreen.svg)](Docs/source_repositories.md)

> **面向 Android 开源项目（AOSP）的系统级源码地图、Manifest 拉取规范与架构研读导航仓库。**
> 梳理 AOSP 三大权威 Manifest 体系、核心平台与 Mainline 模块家族、GKI 内核与工具链源码等价映射，提供去除了二进制 `prebuilts` 后的 **60 个核心源码仓**机器可读拉取清单。

---

## 项目定位与研究边界

AOSP 并非单一 Git 仓库，而是由数百个独立子仓通过 `repo` 与 XML Manifest 协同组成的庞大移动操作系统工程。手写列表只能作为导航索引；若要实现可复现的系统级源码研究，必须冻结权威 Manifest 的分支与修订号。

本仓库以**纯源码研究**为核心原则，确立以下三大权威源边界：

1. **`platform/manifest`**：可完整编译的 Android 平台源码树（推荐初始化分支 `android-latest-release`，2026-05-22 时对应 `android16-qpr2-release`）。
2. **`mirror/manifest`**：`android.googlesource.com` 托管的全量仓库发现镜像（用于全景发现，不作为单一构建目标）。
3. **`kernel/manifest`**：Android 通用内核（GKI）源码与内核构建工具链权威清单（平台树中通常仅含内核预编译产物与集成钩子）。

- **二进制与 Prebuilts 处理原则**：`prebuilts/*` 属于二进制制品或接口快照，不作为源码替代品。拉取清单 [`Docs/source_fetch_manifest.tsv`](Docs/source_fetch_manifest.tsv) 已显式排除纯二进制预编译仓（如 JDK 预编译包），并尽可能将其配对至对应的**上游源码等价仓库**（如 `toolchain/llvm_android`、`toolchain/llvm-project`、`toolchain/android_rust`、`toolchain/rustc`、`toolchain/go`、`toolchain/gcc`、`toolchain/binutils`、`platform/ndk`、`platform/external/qemu` 等）。
- **明确排除项**：闭源 `vendor/` 二进制块、Pixel 出厂与 OTA 镜像、GMS / Google Play 服务与签名生产包、合作伙伴私有 HAL/设备仓、基带/GPU/相机/音频专有固件，以及 OEM 闭源服务与驱动。
- **仓库轻量化**：本地源码目录 `sources/` 已通过 [`.gitignore`](.gitignore) 忽略，本仓库专注维护高质量源码清单、架构边界说明与研读路线。

---

## 核心源码家族与清单结构

[`Docs/source_fetch_manifest.tsv`](Docs/source_fetch_manifest.tsv) 共收录 **60 个核心源码仓库**，与 [`Docs/source_repositories.md`](Docs/source_repositories.md) 共同构成以下 7 大架构分层：

| 架构分层 | 核心代表仓库 | 关键研究关注点 |
|---|---|---|
| **权威 Manifest 与超项目** | `platform/manifest`、`mirror/manifest`、`kernel/manifest`、`platform/superproject` | 仓库拓扑、版本冻结与分支映射机制 |
| **运行时、libc 与核心框架** | `art`、`libcore`、`bionic`、`dalvik`、`frameworks/base`、`frameworks/native`、`frameworks/av`、`frameworks/minikin` | ART 编译/GC、Java 核心库、Bionic libc、AMS/WMS/SurfaceFlinger/媒体框架与文本排版 |
| **系统核心与接口治理** | `system/core`、`system/sepolicy`、`system/apex`、`system/netd`、`system/vold`、`system/update_engine`、`system/tools/aidl`、`system/tools/hidl`、`system/libhidl`、`system/libvintf` | `init` 启动、ADB、SELinux 策略、APEX 模块化、网络/存储守护进程、A/B 更新、AIDL/HIDL 与 Treble VINTF 边界 |
| **构建系统与 HAL 抽象** | `build`、`build/soong`、`build/blueprint`、`build/kati`、`build/bazel`、`hardware/interfaces`、`hardware/libhardware`、`hardware/ril` | Soong/Blueprint 构建图、Kati/Bazel 演进、HAL 接口契约与硬件解耦 |
| **Mainline 模块与外部依赖** | `packages/modules/*`（含 `Connectivity`、`Bluetooth`、`Media`、`Permission`、`Virtualization`、`StatsD`、`Wifi` 等 24+ 模块）、`external/conscrypt`、`external/crosvm` 等 | 可独立更新的 APEX 模块边界、Module SDK 接口快照与外部开源依赖集成 |
| **GKI 内核与工具链源码** | `kernel/common`、`kernel/build`、`kernel/configs`、`kernel/tests`、`toolchain/llvm_android`、`toolchain/llvm-project`、`toolchain/android_rust`、`toolchain/rustc`、`toolchain/go` | Android 通用内核（GKI）、内核构建与配置、LLVM/Clang 与 Rust 工具链源码 |
| **SDK/NDK、测试套件与虚拟设备** | `sdk`、`ndk`、`development`、`tools/base`、`tools/metalava`、`tools/apksig`、`cts`、`test/vts`、`platform_testing`、`tools/tradefederation`、`device/google/cuttlefish`、`device/generic/goldfish`、`external/qemu` | API 治理（Metalava）、APK 签名、CTS/VTS 兼容性测试框架及 Cuttlefish 虚拟设备 |

---

## 目录结构与关键文档导航

```text
learn_aosp/
├── README.md                        # 仓库总览与使用指南（本文件）
├── LICENSE                          # MIT + No Claude (MITNC-1.0) 协议正文
├── .gitignore                       # 忽略本地拉取的 sources/ 目录
└── Docs/
    ├── source_repositories.md       # 经过多轮审校的 AOSP 全景源码地图、模块清单与排除边界
    └── source_fetch_manifest.tsv    # 60 个核心纯源码仓库的机器可读拉取清单（TSV）
```

---

## 快速开始

### 方式一：使用官方 `repo` 工具按权威 Manifest 检出完整源码树

适合需要完整构建或全局交叉检索的源码研究场景：

```bash
# 1. 检出可构建的 Android 平台源码树（使用部分克隆加速）
repo init --partial-clone --no-use-superproject \
  -u https://android.googlesource.com/platform/manifest \
  -b android-latest-release
repo sync -c -j8

# 2. 检出 Android 通用内核源码（如 mainline 或指定 GKI 分支）
repo init -u https://android.googlesource.com/kernel/manifest \
  -b common-android-mainline
repo sync -c -j8

# 3. 如需发现 android.googlesource.com 上的全部托管项目（仅用于检索发现）
repo init --mirror -u https://android.googlesource.com/mirror/manifest -b main
repo sync
```

### 方式二：按本仓库 TSV 清单按需浅克隆单个核心子系统

如果只需快速研读特定模块（例如 `art`、`bionic`、`system-core`、`build-soong`），可直接读取 [`Docs/source_fetch_manifest.tsv`](Docs/source_fetch_manifest.tsv) 拉取到本地 `sources/`：

```bash
git clone https://github.com/weiyangzen/learn_aosp.git
cd learn_aosp

# 示例：仅拉取 art、bionic 与 build-soong 到 sources/
awk -F'\t' 'NR>1 && ($1=="art" || $1=="bionic" || $1=="build-soong") {print $2, $3}' \
  Docs/source_fetch_manifest.tsv | \
while read -r url path; do
  git clone --depth 1 "$url" "$path"
done
```

---

## 推荐研读路线

1. **冻结基线**：初始化 `platform/manifest` 的 `android-latest-release` 分支并导出冻结后的 manifest 快照，确保跨阶段研究版本一致。
2. **核心主干突破**：精读 `art`、`bionic`、`libcore`、`frameworks/base`、`frameworks/native`、`system/core`、`system/sepolicy` 与 `build/soong`，建立从启动、运行时到系统服务与构建系统的全局心智模型。
3. **硬件解耦与接口层**：研读 `hardware/interfaces`、`system/tools/aidl`、`system/libhidl` 与 `system/libvintf`，掌握 Treble 架构下 Framework 与 Vendor 的稳定接口边界。
4. **模块化演进（Mainline & APEX）**：深入 `packages/modules/*`、`system/apex` 及 `prebuilts/module_sdk` 的接口边界，理解 Android 系统组件如何解耦更新。
5. **内核与 GKI 契约**：引入 `kernel/manifest`（如 `common-android-mainline` 或具体 GKI 版本分支），对照平台层理解内核态交互。
6. **工具链源码溯源**：按需拉取 `toolchain/llvm_android`、`toolchain/android_rust` 等源码等价仓，避免仅停留在 `prebuilts/` 黑盒。
7. **全景扩展发现**：借助 `mirror/manifest` 探索当前平台树之外的 AOSP 托管仓库与周边基础设施。

---

## 系列源码研究仓库

本仓库属于 `weiyangzen` 系统级开源基础设施源码研究系列：

| 仓库 | 研究主题 | 当前形态 |
|---|---|---|
| [`learn_aosp`](https://github.com/weiyangzen/learn_aosp) | Android 开源项目（AOSP）系统架构与工具链 | 60 仓清单 + 三大 Manifest 体系与研读导航 |
| [`learn_chromium`](https://github.com/weiyangzen/learn_chromium) | Chromium 现代浏览器内核与渲染/图形/网络生态 | 39 仓清单 + DEPS 边界与研读导航 |
| [`learn_compiler`](https://github.com/weiyangzen/learn_compiler) | Linux 编译器、工具链、eBPF 与构建体系 | 55 仓清单 + 470,740 源码文件全量研究闭环 |
| [`learn_archlinux`](https://github.com/weiyangzen/learn_archlinux) | Arch Linux 系统全栈、桌面、图形、多媒体与容器 | 162 个子模块 + 291,837 源码文件全量研究闭环 |

---

## 开源协议

本仓库中的原创内容（文档、源码地图、拉取清单与架构导航说明等）采用 **MIT + No Claude（`MITNC-1.0` / `LicenseRef-MITNC-1.0`）** 协议开源，完整条款请阅读 [`LICENSE`](LICENSE)。

- 本协议在标准 MIT 开源授权的基础上包含 **No Claude 排除条款（第 2 条）**：明确保留所有权利，不向 Anthropic, PBC 及其关联方、受雇或代为行事的人员/代理、相关爬虫与采集工具（包括但不限于 `ClaudeBot`、`Claude-Web`、`Claude-User`、`Claude-SearchBot`、`anthropic-ai`）以及 Claude / Claude Code 等模型与训练、微调、蒸馏、评测管线授予任何访问、抓取、复制、训练或使用权限。
- **第三方上游声明**：本仓库清单所引用的 AOSP 及各上游开源项目（如 Android Platform、Linux/GKI 内核、LLVM、Rust、QEMU 等）版权均归各自版权方所有，并继续受其原始开源协议（如 Apache-2.0、GPL 等）约束。
