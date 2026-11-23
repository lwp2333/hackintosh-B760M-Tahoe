# macOS Tahoe 26.7.3 功能与优先级验证

用于 **B760M MORTAR WIFI II、i5‑14600K、RX 6750 GRE、G2785V** 和本项目的 [Tahoe EFI](../EFI)。在 **B760M 实机**的终端采集结果。安装流程见 [INSTALL.md](INSTALL.md)。

| 优先级 | 判断标准 |
| --- | --- |
| **P0** | 能从 U 盘启动 Tahoe，键鼠和显示可用，迁移 EFI 后能从内置盘独立启动 |
| **P1** | 日用功能。包括独显、4K 120 Hz、P/E 核总数和线程数、USB、网络、音频和睡眠 |
| **P2** | 按用途验收的功能。包括隔空投送、高刷附加模式、OTA 和实验性核显 |

每项记为 **通过、失败或未测**，并记录依据。若这次重装主要为了 4K 120 Hz，验证时优先记录该项的实测结果。

## P0 启动、系统版本和引导验证

### P0-0 安装介质的静态校验

在 `EFI` 文件夹的上一级目录运行。解压 [OpenCore 1.0.8 RELEASE](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8) 后，把下方的工具路径换成实际路径。若在 U 盘上调过配置，对 U 盘里的那份重复校验。

~~~sh
plutil -lint EFI/OC/config.plist EFI/OC/Kexts/USBMap.kext/Contents/Info.plist
tahoe_ocvalidate="$HOME/Downloads/OpenCore-1.0.8-RELEASE/Utilities/ocvalidate/ocvalidate"
"$tahoe_ocvalidate" EFI/OC/config.plist
~~~

预期 `plutil` 报告 `OK`，`ocvalidate` 报告 `No issues found`。

### P0-1 版本和启动 EFI

按安装教程从 **F11 → 安装 U 盘 → Tahoe** 进入桌面，运行下面的命令。

~~~sh
sw_vers
uname -r
sysctl -n hw.model
nvram opencore-version
nvram boot-args
csrutil status
~~~

| 检查项 | 预期 |
| --- | --- |
| `ProductVersion` 和 `BuildVersion` | `26.7.3`、`25G342` |
| `uname -r` | Darwin `25.x` |
| `hw.model` | `MacPro7,1` |
| `opencore-version` | 能看到对应 OpenCore 1.0.8 的版本标识 |
| 启动参数 | `keepsyms=1 alcid=13 revpatch=sbvmm sbcmdelay=3000` |
| SIP | 当前 EFI 配置值为 `00000000`，实机结果以 `csrutil status` 为准 |

用键鼠操作登录和桌面。重启后再从 U 盘引导进入 Tahoe，确认系统宗卷、键鼠和显示仍可用。迁移 EFI 后拔掉 U 盘，用 **F11** 选内置盘的 UEFI 项，再用 `sw_vers` 和 `nvram opencore-version` 核对。

### P0-2 驱动加载

~~~sh
kmutil showloaded | grep -Ei 'Lilu|VirtualSMC|CpuTopologyRebuild|NootRX|LucyRTL8125|AppleALC|SimpleHDA|SimpleBCM|BlueToolFixup'
~~~

Tahoe 下核对 `SimpleHDA` 和 `SimpleBCM`。这两项由 OpenCore 按 `MinKernel/MaxKernel` 的 `25.0.0/25.99.99` 范围注入。`USBMap` 是属性注入，端口是否有效用下方 USB 方法查看。[OpenCore 1.0.8 版本过滤实现](https://github.com/acidanthera/OpenCorePkg/blob/1.0.8/Library/OcMainLib/OpenCoreKernel.c#L577-L594)

## P1 独显 Metal 与 4K 120 Hz

~~~sh
system_profiler SPDisplaysDataType
kmutil showloaded | grep -i NootRX
~~~

- **Metal**。系统信息中独显报告约 **12 GB** 显存、支持 Metal，G2785V 列在独显下。打开实际应用或播放一段本地视频，观察有无花屏、黑屏、界面卡死。
- **Ventura 基线（可选）**。需对照时，在抹掉 Ventura 13.7 前，把显示报告、使用的 EFI 和 G2785V 的输入信号信息记录到外置备份盘。若 Ventura 能用这份 U 盘 EFI 启动，可用同一份 EFI 采集两边的数据。
- **测试条件**。用 **同一根 DP 线、同一个 RX 6750 GRE DP 口、同一个 G2785V DP 输入**。只接这一台屏，暂关 HDR。在 Tahoe 的「系统设置 → 显示器」选择 **3840×2160**，查看能否选固定 **120 Hz** 或约 **119.88 Hz**。
- **通过标准**。选中后以 **G2785V 自己的输入信号信息页**为准，应显示 **3840×2160、约 120 Hz**。记录重启或睡眠唤醒后是否能恢复该模式。显示设置中的「看起来像」是界面缩放，实际输入以显示器信息为准。[G2785V 官方规格](https://www.titanarmy.cn/product/legacy-529/)

| 系统 | 版本与构建 | NootRX 已加载 | 可选刷新率 | 显示器实际输入 | 重启或唤醒后 |
| --- | --- | --- | --- | --- | --- |
| Ventura 13.7（抹掉前，可选） |  |  |  |  |  |
| Tahoe |  |  |  |  |  |

系统列表只有 60 Hz 时，可在实体 G2785V 的 BetterDisplay 菜单用 `Display Mode → Show All` 检查完整模式。仍找不到时，在 Tahoe 采集 EDID 和链路报告。若提前保存了 Ventura 的同条件报告，可以一起对照。报告文件名会带上当前系统版本。[显示模式列表说明](https://betterdisplay.pro/guide/faq/scaling/missing-mode-list/)

~~~sh
ioreg -lw0 | grep '"IODisplayEDID"'
/System/Library/Extensions/AppleGraphicsControl.kext/Contents/MacOS/AGDCDiagnose \
  -a > "$HOME/Desktop/G2785V-DP-$(sw_vers -productVersion).txt" 2>&1
~~~

从 EDID 看有没有 4K 120 Hz 时序，链路报告分开看接收端能力和当前链路。60 Hz 档的当前速率或 DSC 状态单独不足以判断上限。若已有 Windows，可用同线同口看「高级显示」的**主动信号模式**作为对照。记录 Tahoe 上 SimpleBCM 是否启用。若同时出现显示识别异常，可在测试 U 盘单独关闭 SimpleBCM 后复测。[VESA DP 1.4 链路说明](https://vesa.org/featured-articles/vesa-rolls-out-early-certification-program-for-video-source-and-display-products-using-hbr3-high-bandwidth-link-rate/) · [SimpleBCM 与 NootRX 共存案例](https://github.com/laobamac/SimpleBCM/issues/17)

## P1 14600K 的 P 核、E 核和超线程

1. 在 BIOS 核对 **6 个 P 核、8 个 E 核**均开启，Intel Hyper‑Threading 已启用。i5‑14600K 规格为 **14 核、20 线程**，其中 P 核合计提供 12 个线程，E 核合计提供 8 个线程。[Intel i5‑14600K 规格](https://www.intel.com/content/www/us/en/products/sku/236799/intel-core-i5-processor-14600k-24m-cache-up-to-5-30-ghz/specifications.html)
2. 在 Tahoe 核对报告的物理核心与逻辑线程数。当前 EFI 的 CpuTopologyRebuild 2.0.2 使用默认模式，预期看到 **14 物理核、20 逻辑线程**。记录实测值与 BIOS 状态。[CpuTopologyRebuild 模式说明](https://github.com/b00t0x/CpuTopologyRebuild#boot-arguments)
3. 打开「活动监视器 → 窗口 → CPU 历史记录」，运行平时的多线程工作负载，观察逻辑 CPU 活动与稳定性。线程数用于核对拓扑暴露情况，P/E 核的具体调度与性能需看对应工作负载的实测。

~~~sh
sysctl hw.physicalcpu hw.logicalcpu hw.physicalcpu_max hw.logicalcpu_max
kmutil showloaded | grep -i CpuTopologyRebuild
~~~

如果机器报告 14/14，先核对 BIOS 的超线程状态。如果报告 6 核，核对当前是否从测试 EFI 启动，以及有效启动参数里是否出现了 `ctrsmt=full`。

## P1 USB 与机箱前置接口

当前 USBMap 里有 9 条有效逻辑映射。用 USB 2.0 与 USB 3.x 设备验证常用的前后口，USB 3.x 插口分别核对两种设备能否识别。对前后 Type‑C 各测正反两面。后置的 GL3590 Hub、前置的 GL850G Hub 及 BCM94360CD 的内部蓝牙 USB 归属要结合端口树判断。[微星主板 USB 架构图](https://download-2.msi.com/archive/mnu_exe/mb/MAGB760MMORTARII_MAGB760MMORTARWIFIII_EN.pdf#page=54)

~~~sh
system_profiler SPUSBDataType
ioreg -p IOUSB -w0 -l
ioreg -p IOService -r -c AppleUSBXHCIPCI -d 1 -l -w0 | grep -E 'XHCI@|"ports"|"port-count"'
~~~

通过项要有识别、可读写、重插有效等实际结果。每个口记录 **物理位置、设备、方向、系统报告的连接档位、是否成功**。5／10／20 Gbps 的验证需要相应速率的设备和线。实测发现缺口时，记录端口位置后再调整映射。

## P1 有线网、板载音频、Wi‑Fi 与蓝牙

| 项目 | 怎么验证 | 通过标准 |
| --- | --- | --- |
| RTL8125BG 有线网 | 插网线，确认有线接口拿到 IP，打开网页或访问局域网。用 `networksetup -listallhardwareports` 找接口名，再用 `ifconfig en0` 查看状态，按实际名称替换 `en0` | 能联网。若链路两端与网线支持 2.5GbE，应协商到相应档位 |
| ALC897 板载音频 | 核对 `AppleALC` 和 `SimpleHDA` 已加载，启动参数有 `alcid=13`。在「系统设置 → 声音」分别测试前置、后置 3.5 mm 耳机和所用的麦克风 | 所测输出有实际声音，所测输入有电平与录音。显示器音频单独记录。[SimpleHDA 1.0.2 说明](https://github.com/laobamac/SimpleHDA/releases/tag/v1.0.2) |
| BCM94360CD Wi‑Fi | 核对 `SimpleBCM`，临时断开有线，用 Wi‑Fi 加入平时的网络，访问网页，再测试关闭与重新打开 Wi‑Fi | Wi‑Fi 能独立联网并能重连。[SimpleBCM 1.2.1 说明](https://github.com/laobamac/SimpleBCM/releases/tag/v1.2.1) |
| BCM94360CD 蓝牙 | 在系统设置里配对一个实际设备，检查键鼠输入或耳机播放，再测试重启与唤醒后自动重连 | 设备能配对、正常工作并能重连。若无控制器，先查内部 USB 端口 |

~~~sh
system_profiler SPAudioDataType SPAirPortDataType SPBluetoothDataType
~~~

## P1 睡眠、唤醒与关机

保存工作后，从苹果菜单让机器睡眠，再唤醒。核对 DP 输入、Metal、USB 键鼠、音频、有线和无线是否恢复。重新测试一次并记下失败出现的阶段。另从 Tahoe 关机后冷启动一次，确认从期望的 EFI 进入系统。

~~~sh
pmset -g assertions
pmset -g log | grep -Ei 'Entering Sleep|Wake from|DarkWake|Wake reason' | tail -n 30
~~~

通过标准是睡眠能进入，唤醒后显示和日用设备能恢复，关机及重新开机正常。

## P2 按用途追加检查

- **隔空投送**。在两端启用 Wi‑Fi 和蓝牙，用一台已知可用的 Apple 设备，分别做 B760M 发出和接收的小文件测试。记录能否发现对方、传输是否完成。
- **144／165 Hz、HDR 和 Adaptive‑Sync**。先取得 4K 120 Hz SDR 基线，再逐项打开或切换。每次记录物理分辨率、刷新率、HDR 状态和实际稳定性。
- **OTA**。在 Tahoe 用「软件更新」或 `softwareupdate --list` 查看。若当时没有更新可装，标记未测。有适用更新时，单独验证下载、重启安装、新版本启动与主要驱动。当前 EFI 配了 `revpatch=sbvmm` 用于辅助检测。[RestrictEvents 参数说明](https://github.com/acidanthera/RestrictEvents)
- **UHD 770 和 Quick Sync**。当前 WhateverXe 预置处于关闭状态。若另做核显实验，按 [README 的实验性核显加速](../README.md#实验性核显加速) 准备单独测试，检查核显 Metal，并用实际编解码应用验证是否走 Intel 硬件路径。

## 验证记录

| 优先级 | 项目 | 结果 | 证据或现象 |
| --- | --- | --- | --- |
| P0 | U 盘启动、版本、重启与内置盘独立启动 |  |  |
| P1 | 独显 Metal、4K 120 Hz 和唤醒后的刷新率 |  |  |
| P1 | CPU 14 核 20 线程 |  |  |
| P1 | USB、有线、音频、Wi‑Fi、蓝牙和睡眠 |  |  |
| P2 | 隔空投送、HDR／高刷、OTA、实验性核显 |  |  |

记录系统构建号、使用的 EFI 和失败阶段。在对外分享系统信息时，可遮掉机器序列号、UUID、网卡地址和个人网络名称。
