# 微星 MAG B760M MORTAR WIFI II macOS Tahoe EFI

这份 EFI 用于全新安装 **macOS Tahoe 26.7.3**，使用 Apple 仍支持的 **MacPro7,1** 对应机型。Apple 于 2026 年 11 月 9 日发布 26.7.3。 [Apple 安全发布](https://support.apple.com/en-us/100100) · [Tahoe 机型列表](https://support.apple.com/en-us/122867)

项目根目录的 `EFI/` 内含为 MacPro7,1 生成的本机 SMBIOS 身份字段。重装前先将 Ventura 13.7 的重要文件和原系统盘 EFI 备份到另一块盘，再用安装 U 盘引导。转发配置前请移除机器身份字段。

[安装教程](docs/INSTALL.md) · [功能验证与优先级](docs/VERIFY.md)

## 硬件与设置

| 硬件 | EFI 的设置 |
| --- | --- |
| i5-14600K | 沿用 CPUID `0x000A0655`、`ProvideCurrentCpuInfo` 和 `SSDT-PLUG-ALT`。CpuTopologyRebuild 2.0.2 使用默认模式。在 BIOS 启用全部大小核时，macOS「系统信息」显示 14 核，超线程开启时仍为 20 个逻辑线程。 |
| 撼讯 RX 6750 GRE 12 GB | 采用包含 Navi 22 固件的 NootRX，由它处理 AGDP。试启动时将显示器接在独显的 DP 或 HDMI 上。 |
| RTL8125BG 有线网 | LucyRTL8125Ethernet 升至 1.2.4，用有线下载和安装。 |
| Realtek ALC897 | AppleALC 1.9.8、`alcid=13` 和 SimpleHDA 1.0.2 配合恢复 Tahoe 的板载模拟音频。前置和后置 3.5 mm 插孔需实机验证。 |
| BCM94360CD | Tahoe 的 Wi‑Fi 用 SimpleBCM 1.2.1，蓝牙沿用 BlueToolFixup 2.7.2。设备连接、睡眠唤醒和隔空投送需分别验证。 |
| 金百达 DDR5 16 GB × 2、WD Black SN850X 1 TB | 使用现有 BIOS 与 NVMe 配置，并在实机测试时检查睡眠和唤醒。 |

[MSI 主板规格](https://www.msi.com/Motherboard/MAG-B760M-MORTAR-WIFI-II/Specification) · [AppleALC 支持列表](https://github.com/acidanthera/AppleALC/wiki/Supported-codecs) · [CpuTopologyRebuild 设置](https://github.com/b00t0x/CpuTopologyRebuild) · [SimpleHDA 1.0.2](https://github.com/laobamac/SimpleHDA/releases/tag/v1.0.2) · [SimpleBCM 1.2.1](https://github.com/laobamac/SimpleBCM/releases/tag/v1.2.1)

## 整理结果

- OpenCore 1.0.8 RELEASE 的 `BOOTx64.efi`、`OpenCore.efi`、`OpenRuntime.efi`、`OpenCanopy.efi` 和 `ResetNvramEntry.efi` 成套更新，并在 `UEFI → Drivers` 补齐 1.0.8 的 `HideVerbose`。沿用原来的 BsxM1 主题和 HfsPlus。 [OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8)
- 清理未加载的 UEFI 驱动和工具、停用的补丁、未用主题、重复的 `oldConfig.plist` 和 AppleDouble 文件。去掉停用的 Ventura 版 AirportItlwm、WhateverGreen，以及可选的 GPU 和主板传感器驱动。SMCProcessor 仍可用于 CPU 温度。
- 原来的 USBMap 与 USBPorts 同时匹配这台机器的 XHCI，端口表有差异。原配置还加载了 USBToolBox，却未注入 UTBMap。EFI 加载原 USBMap 的 9 个有效端口，机型匹配已切换到 MacPro7,1，USB 电源由 SSDT-USBX 处理。前后 USB2/USB3、Type‑C 的两种插入方向和博通蓝牙接头都需实测。若少了端口，基于实机识别结果重新映射。 [USBMap](https://github.com/corpnewt/USBMap) · [USBToolBox](https://github.com/USBToolBox/kext)
- SMBIOS 改为 MacPro7,1，使用对应机型生成的 SystemSerialNumber、MLB 和 SystemUUID。CPU 和启动内存相关 Quirks 沿用原配置。`LauncherOption=Disabled` 用于从 U 盘一次性试启动。
- `SecureBootModel=Disabled`，RestrictEvents 的 `revpatch=sbvmm` 用于辅助 OTA 检测。SimpleHDA 和 SimpleBCM 的加载范围是 Darwin 25（Tahoe）。无线驱动使用 `sbcmdelay=3000`，参考了 Tahoe 26.7.3 上 SimpleBCM 与 NootRX 共存的实测。 [OpenCore Apple Secure Boot 指南](https://dortania.github.io/OpenCore-Install-Guide/config.plist/security.html) · [驱动共存记录](https://github.com/laobamac/SimpleBCM/issues/17)

## 从 U 盘全新安装 Tahoe 26.7.3

1. 备份系统数据和原 EFI。制作 Apple 的 Tahoe 完整安装 U 盘，再把本项目的整个 `EFI` 目录放进 U 盘 FAT32 EFI 分区根目录。若使用终端下载，在兼容系统上先运行 `softwareupdate --list-full-installers`，确认有 26.7.3 后运行 `softwareupdate --fetch-full-installer --full-installer-version 26.7.3`。 [下载完整安装器](https://support.apple.com/en-us/102662) · [制作安装盘](https://support.apple.com/en-us/101578)
2. 开机按微星 **F11**，选 U 盘的 UEFI 启动项，再选 **Install macOS Tahoe**。进安装器后，打开磁盘工具，确认原 Ventura 的系统宗卷并选择 **抹掉宗卷组**，新宗卷命名为 **Tahoe**，格式选 **APFS**。 [完整安装教程](docs/INSTALL.md)
3. 把 macOS 装到 **Tahoe**。安装重启期间继续用 **F11** 从 U 盘引导，有 **macOS Installer** 时选它继续。安装完成后选择内置盘的 **Tahoe**。
4. 首轮用有线网和 RX 6750 GRE 的 DP 输出。进桌面后确认 Metal、常用 USB 口及板载音频，再测 Wi‑Fi、蓝牙和睡眠唤醒。若遇到进桌面时黑屏，可在 U 盘的 `Kernel → Add` 暂时禁用 SimpleBCM，再确认独显输出。
5. 确认能从 U 盘稳定进入 Tahoe 后，再把验证过的 EFI 迁移到内置盘，拔掉 U 盘核对内置引导。

在 B760M 上核对系统版本和驱动加载。

~~~sh
nvram -p | grep opencore-version
sw_vers
system_profiler SPDisplaysDataType
kmutil showloaded | grep -Ei 'NootRX|LucyRTL8125|AppleALC|SimpleHDA|SimpleBCM|BlueToolFixup'
ioreg -p IOService -r -c AppleUSBXHCIPCI -d 1 -l -w0 | grep -E 'XHCI@|"ports"|"port-count"'
csrutil status
~~~

测 4K 120 Hz 时，用同一根 DP 线和同一对接口连接 RX 6750 GRE 与 G2785V。关闭 HDR，选择 3840×2160，检查显示器信息页的实际输入刷新率。

## 实验性核显加速

EFI 预置了 `AMFIAnchor.kext`、`AMFIAnchorInjector.kext` 和 `WhateverXe.kext`，三项默认禁用。14600K 的 UHD 770 属于 Raptor Lake-S。上游已列出这组设备 ID，现有桌面成功记录来自 Tahoe 虚拟机直通。本机的裸机输出、Metal 和与 NootRX 共存仍需实测。 [WhateverXe 兼容性](https://github.com/b00t0x/WhateverXe/blob/0.8.3/README.md#compatibility) · [Raptor Lake-S 测试记录](https://github.com/b00t0x/WhateverXe/issues/82)

### 启用

1. 在 B760M 上准备 **Sequoia 15.8.x** 测试系统，优先使用备用卷。将这份 EFI 复制到 U 盘，通过 **F11** 选择测试引导。
2. 在微星 BIOS 的 `Integrated Graphics Configuration` 中保留 `Initiate Graphic Adapter=PEG`，启用 `IGD Multi-Monitor`。如果 BIOS 提供该选项，设 `DVMT Pre-Allocated` 为 **96 MB**。测试主板输出时，在启动前给主板 HDMI 或 DP 接上显示器。 [微星 BIOS 手册](https://download-2.msi.com/archive/mnu_exe/mb/Intel700BIOS.pdf) · [WhateverXe 显存设置](https://github.com/b00t0x/WhateverXe/blob/0.8.3/README.md#dvmt)
3. 在 U 盘的 `config.plist → Kernel → Add` 将三项预置 Kext 的 `Enabled` 设为 `true`。已有顺序为 `Lilu → AMFIAnchor → AMFIAnchorInjector → WhateverXe`。保留 NootRX 供独显使用。 [AMFIAnchor 加载说明](https://github.com/b00t0x/AMFIAnchor/blob/0.1.2/README.md#install-with-opencore)
4. 在 `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82` 配置以下值。把 `csr-active-config` 同时加入 `NVRAM → Delete` 下同一 GUID 的数组，以覆盖固件里旧的 SIP 值。上游图形包要求放宽部分 SIP，AMFI 保持开启，由 AMFIAnchor 注册图形包使用的签名 CA。 [WhateverXe 安装说明](https://github.com/b00t0x/WhateverXe/blob/0.8.3/README.md#installation)

   | 字段 | 类型 | 值 |
   | --- | --- | --- |
   | `boot-args` | String | `keepsyms=1 alcid=13 revpatch=sbvmm sbcmdelay=3000 -allow3d -disablegfxfirmware` |
   | `csr-active-config` | Data | `03080000`，XML 中的 Base64 为 `AwgAAA==` |

   若实测 DVMT 固定为 **60 MB**，在 `boot-args` 再追加 `-igfxdvmt`。在 `DeviceProperties → Add` 的核显路径（通常是 `PciRoot(0x0)/Pci(0x2,0x0)`）添加两项 Data。设 `framebuffer-patch-enable` 为 `01000000`，`framebuffer-stolenmem` 为 `0000C003`。 [60 MB 配置说明](https://github.com/b00t0x/WhateverXe/blob/0.8.3/README.md#dvmt)
5. 用测试 EFI 启动 Sequoia。运行 `ioreg -r -c AMFIAnchor -l`，确认 `InstallStatus` 为 `1` 且 `LoadedAnchors` 包含 `b00t0x`。然后在测试系统里安装 `WhateverXe-Graphics-0.4.4.pkg`。安装成功后仍从测试 EFI 重启。图形包会写入测试系统的 `/Library` 并重建辅助内核集合。 [图形包发行页](https://github.com/b00t0x/WhateverXe-Graphics/releases/tag/v0.4.4) · [安装说明](https://github.com/b00t0x/WhateverXe-Graphics#install)

### 验证与回退

```sh
kmutil showloaded | grep -Ei 'WhateverXe|AMFIAnchor|AppleIntelTGL'
system_profiler SPDisplaysDataType
```

在显示报告里找到 **Intel UHD Graphics 770** 自己的 Metal 项，并检查独显输出是否正常。若目标是 Quick Sync，再用实际应用验证核显硬件编解码。

需要回退时，在可启动的测试系统中运行对应版本的官方卸载脚本 `sudo bash ./uninstall.sh`，等待辅助内核集合重建。然后禁用三项实验 Kext，移除为试验追加的启动参数和核显属性，将 `csr-active-config` 恢复为 Data `00000000`，并保留同名 `Delete` 项完成一次启动，再用 `csrutil status` 确认 SIP 恢复。如果测试系统无法启动，用 **F11** 选原 EFI 和原系统卷恢复使用。SIP 值保存在固件 NVRAM，恢复时仍需用上述 `Delete` 配置覆盖。 [官方卸载脚本](https://github.com/b00t0x/WhateverXe-Graphics/blob/v0.4.4/uninstall.sh) · [OpenCore NVRAM 规则](https://dortania.github.io/docs/latest/Configuration.html#nvram)

## 版本与校验

| Kext | 版本 |
| --- | --- |
| Lilu | 1.7.2 |
| VirtualSMC、SMCProcessor | 1.3.8 |
| CpuTopologyRebuild | 2.0.2 |
| NootRX | 1.0.0，`a65f2d6` 源码本地编译 |
| LucyRTL8125Ethernet | 1.2.4，plist 版本字段为 1.2.400 |
| RestrictEvents | 1.1.6 |
| AppleALC | 1.9.8 |
| SimpleHDA | 1.0.2 RELEASE，Tahoe |
| BlueToolFixup | 2.7.2 |
| SimpleBCM | 1.2.1 RELEASE，Tahoe |
| USBMap | 原机映射 1.0 |
| WhateverXe | 0.8.3 |
| AMFIAnchor | 0.1.2 |
| AMFIAnchorInjector | 1.0.0 |

NootRX 新仓库 2026 年 11 月 21 日的 CI 包缺少 Navi 22 固件。本版从维护者此前通过 CI 的 `a65f2d6` 编译 x86_64 Release，核对了产物中的 76 个二进制固件文件。驱动可执行文件 SHA‑256 为 `e55f6c603d1dd2c516543d3d77e6e823f2785a7f9dbb7fcf46c70c398f227c8e`。 [NootRX 构建用提交](https://github.com/ChefKissInc/NootRX/commit/a65f2d6128af33af86ba58ddc5c609d635ab4fa6) · [新仓库 CI 记录](https://git.chefkiss.dev/AppleHax/NootRX/actions/runs/545)

SimpleHDA 和 SimpleBCM 的 RELEASE 包已核对 GitHub 发布页的 SHA‑256。当前配置通过 OpenCore 1.0.8 的 `ocvalidate`、plist 格式和 kext 路径检查。B760M 的 Tahoe 启动、设备功能和 4K 120 Hz 尚待实机验证。
