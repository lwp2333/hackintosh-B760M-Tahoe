# macOS Tahoe 26.7.3 全新安装教程

## 本机 PC 配置

| 部件 | 本机配置与安装时的设置 |
| --- | --- |
| 主板 | 微星 **MAG B760M MORTAR WIFI II**，Intel B760 芯片组，LGA1700，Micro-ATX。使用 UEFI 启动，开机按 F11 选择启动设备。 [微星规格](https://www.msi.com/Motherboard/MAG-B760M-MORTAR-WIFI-II/Specification) |
| 处理器 | Intel **Core i5‑14600K**，第 14 代桌面处理器，6 个 P 核、8 个 E 核，共 **14 核**。全部核心启用且 P 核开启超线程时，共 **20 线程**。P 核最高睿频 5.3 GHz，E 核最高睿频 4.0 GHz，24 MB 三级缓存。EFI 中 CpuTopologyRebuild 使用默认模式。 [Intel 规格](https://www.intel.com/content/www/us/en/products/sku/236799/intel-core-i5-processor-14600k-24m-cache-up-to-5-30-ghz/specifications.html) |
| 内存 | 金百达 **DDR5 32 GB（2 × 16 GB）**。内存料号、当前速率和 XMP 档位以实机 BIOS 为准。 |
| 独显 | 撼讯（PowerColor）**Radeon RX 6750 GRE 12 GB**，RDNA 2 / Navi 22，192-bit GDDR6。使用这份 EFI 内含 Navi 22 固件的本地构建版 NootRX，安装时用独显的 DP 口输出。 [AMD 规格](https://www.amd.com/content/dam/amd/en/documents/partner-hub/radeon/amd-radeon-rx-6000-series-quick-reference-competitive.pdf) |
| 核显 | **Intel UHD Graphics 770**，集成于 i5‑14600K。当前 EFI 的 WhateverXe 预置项默认禁用。 |
| 固态硬盘 | 西部数据 **WD_BLACK SN850X 1 TB**，M.2 2280 NVMe，PCIe 4.0 ×4。 [SN850X 规格](https://www.sandisk.com/products/ssd/internal-ssd/wd-black-sn850x-nvme-ssd) |
| 板载有线网络 | **Realtek RTL8125BG**，2.5 GbE。安装时优先用有线网络，由 LucyRTL8125Ethernet 驱动。 |
| 无线网络与蓝牙 | **Broadcom BCM94360CD**。Tahoe 的 Wi‑Fi 使用 SimpleBCM，蓝牙使用 BlueToolFixup，进桌面后分别验证。 |
| 板载音频 | **Realtek ALC897**。前置和后置 3.5 mm 模拟音频使用 AppleALC、`alcid=13` 和 Tahoe 的 SimpleHDA。 |
| 主板 USB | 后置 4 个 USB 2.0、3 个 10 Gb/s Type‑A、1 个 20 Gb/s Type‑C。当前 EFI 的 USBMap 有 9 条有效逻辑端口映射，实际可用端口和速率以实机测试为准。 |
| 显示器 | 泰坦军团 **G2785V**，26.5 英寸 QD‑OLED，原生 **3840 × 2160、165 Hz**。通过 DisplayPort 直连 RX 6750 GRE。原 Ventura 13.7 只显示 60 Hz，重装后先用同一根 DP 线、同一对接口验证 **4K 120 Hz**。 [泰坦军团规格](https://www.titanarmy.cn/product/legacy-529/) |

使用本项目的 [EFI](../EFI)（**OpenCore 1.0.8、MacPro7,1**）从 U 盘启动安装器，抹掉旧 Ventura 13.7 的 APFS 宗卷组后全新安装 Tahoe。目标版本为 **26.7.3，构建号 25G342**。 [项目配置说明](../README.md) · [Apple 26.7.3 发布说明](https://support.apple.com/en-us/149719)

## 1. 备份数据并确认目标盘

| 用途 | 准备什么 |
| --- | --- |
| 安装 U 盘 | 建议 32 GB 或以上，可清空。下文命名为 `TAHOEUSB` |
| 外置备份 | 把 Ventura 的重要文件和原系统盘的整个 `EFI` 文件夹备份到另一块盘，打开几项文件确认可读 |
| Tahoe 安装目标 | 在 Ventura 的「磁盘工具 → 显示 → 显示所有设备」里，记录当前系统宗卷名称、所在 SSD 的型号和容量。下文用 `Macintosh HD` 举例，新系统宗卷命名为 `Tahoe` |

- 如需比较刷新率，抹掉旧系统前先把 Ventura 的显示报告和显示器实际输入刷新率存到备份盘。 [4K 120 Hz 验证方法](VERIFY.md#p1-独显-metal-与-4k-120-hz)
- 将显示器通过 DP 接到 **RX 6750 GRE**，键鼠和安装盘用可识别的主板 USB 口直连。以原来能启动 Ventura 的 BIOS 设置为起点，使用 UEFI 启动。若 U 盘引导报 `Security Violation`，再到 BIOS 核对主板的 Secure Boot 设置。 [微星主板手册](https://download-2.msi.com/archive/mnu_exe/mb/MAGB760MMORTARII_MAGB760MMORTARWIFIII_EN.pdf)
- 可在 Ventura 里运行 `nvram boot-args` 记录原值。两份 EFI 共用主板 NVRAM，从 U 盘启动时可能更新这里的启动参数。

## 2. 下载 Tahoe 26.7.3 完整安装器

在可下载该版本的 macOS 上打开终端，先列出完整安装器，再下载目标版本。

~~~sh
softwareupdate --list-full-installers
softwareupdate --fetch-full-installer --full-installer-version 26.7.3
~~~

如果列表里没有 26.7.3，或提示 `Update not found`，可下载 [Apple CDN 的 Tahoe 26.7.3 InstallAssistant.pkg](https://swcdn.apple.com/content/downloads/02/21/142-54128-A_OWMUBNYT6S/xlorkwl2msc8dgn34ayr8dk2jm8xka68z3/InstallAssistant.pkg) 并打开它，把安装器放进「应用程序」。确认里面有 **Install macOS Tahoe.app**。如果安装器自动打开，用 **⌘Q** 退出，接着制作 U 盘。[Apple 下载完整安装器说明](https://support.apple.com/en-us/102662)

## 3. 制作安装 U 盘并放入 EFI

1. 插入可清空的 U 盘。在「磁盘工具」点「显示所有设备」，选择 **U 盘设备本身**，核对名称与容量后抹掉。名称填 `TAHOEUSB`，格式选 **Mac OS 扩展（日志式）**，方案选 **GUID 分区图**。
2. 在终端执行下面的命令。系统提示抹掉时，核对目标为 `TAHOEUSB` 后再输入 `Y`。完成后数据卷一般会改名为 **Install macOS Tahoe**。[Apple 启动安装盘命令](https://support.apple.com/en-us/101578)

~~~sh
sudo "/Applications/Install macOS Tahoe.app/Contents/Resources/createinstallmedia" \
  --volume /Volumes/TAHOEUSB
~~~

3. 用下列命令找到这块 U 盘。识别包含 **Install macOS Tahoe** 的外置物理盘，记下**同一块盘**上 EFI 那一行的编号。

~~~sh
diskutil list external physical
~~~

4. 挂载这个小型 EFI 分区。以下以 `disk4s1` 为例，两行都要换成刚确认的实际编号。以 `Mount Point` 输出为准，多个同名分区可能挂载在不同路径。

~~~sh
sudo diskutil mount disk4s1
diskutil info disk4s1 | grep 'Mount Point'
~~~

5. 用 Finder 打开该挂载点，把本项目**整个 `EFI` 文件夹**复制到分区根目录。核对结构如下。[OpenCore 安装盘结构](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/mac-install.html)

~~~text
U 盘的 FAT32 EFI 分区
└── EFI
    ├── BOOT
    │   └── BOOTx64.efi
    └── OC
        ├── OpenCore.efi
        ├── config.plist
        └── Kexts
~~~

## 4. 从 U 盘启动并抹掉 Ventura 13.7

1. 开机按 **F11**，选择 U 盘的 **UEFI 启动项**。在 OpenCore 选择 **Install macOS Tahoe**。若目标项隐藏，按 **空格**显示辅助项。
2. 确认能进安装器，键鼠和画面正常。打开「磁盘工具」，点「显示 → 显示所有设备」。
3. 按备份前记录的型号和容量找到原系统盘，展开对应 APFS 容器，选中 Ventura 的**系统宗卷**，例如 `Macintosh HD`。旧系统的用户数据通常在配对的 `Macintosh HD - Data` 宗卷。
4. 选中系统宗卷后点「抹掉」，名称填 **Tahoe**，格式选 **APFS**，然后点 **抹掉宗卷组**。这会清除旧系统以及对应数据宗卷中的账号、应用和文件。同盘如有 Windows、其他数据宗卷或 EFI 分区，应保留在操作范围之外。 [Apple 抹掉系统宗卷组说明](https://support.apple.com/zh-cn/102639)
5. 确认出现新的 **Tahoe** 宗卷后，退出「磁盘工具」。

如果没看到「抹掉宗卷组」，先重新核对选中的项。可从安装器的「实用工具 → 终端」运行下面两条命令，确认 APFS 容器对应的物理盘和旧宗卷的 `System`、`Data` 角色，确认后再抹掉。

~~~sh
diskutil list
diskutil apfs list
~~~

## 5. 安装 Tahoe 并完成首次启动

1. 回到安装器，选择 **安装 macOS Tahoe**，目标选刚创建的 **Tahoe** 宗卷。如果安装器只显示默认宗卷，点「显示所有磁盘」再选。
2. 安装可能重启多次。每次继续走 **F11 → U 盘 → OpenCore**。有 **macOS Installer** 时选择它继续，安装完成后选择内置盘的 **Tahoe**，进入首次设置。 [OpenCore 安装和重启流程](https://dortania.github.io/OpenCore-Install-Guide/installation/installation-process.html)
3. 首次设置优先用 RTL8125BG 有线网。进入桌面后检查系统和机型，再做 [P0 与日用功能验证](VERIFY.md)。

~~~sh
sw_vers
uname -r
sysctl -n hw.model
kmutil showloaded | grep -Ei 'NootRX|AppleALC|SimpleHDA|SimpleBCM|LucyRTL8125|BlueToolFixup'
~~~

预期系统是 `26.7.3`，目标构建为 `25G342`，Darwin 内核主版本为 `25`，机型为 `MacPro7,1`。

## 6. 常见卡点

| 现象 | 先检查什么 |
| --- | --- |
| F11 没有 U 盘 UEFI 项 | U 盘是否为 GUID，FAT32 EFI 分区的 `EFI/BOOT/BOOTx64.efi` 是否存在，主板能否识别这个 USB 口 |
| OpenCore 找不到 **Install macOS Tahoe** | 在菜单按空格。核对安装数据卷已制作完成，并确认启动的是 U 盘的 EFI |
| 停在 `Still waiting for root device` | 把安装盘直连一个确认可用的主板 USB 口，重新引导。检查现有 USBMap 是否覆盖所用端口 |
| 首次安装后又回到安装首页 | 重启后从同一 U 盘进 OpenCore，选择目标盘上的 **macOS Installer** 继续 |
| 苹果标志之后黑屏 | 先确认显示器接在独显，以及 DP 输入正确。若加载图形界面时仍黑屏，可在 **U 盘 EFI** 的 `Kernel → Add` 中仅暂时关闭 `SimpleBCM.kext`，以有线网重试。[SimpleBCM 与 NootRX 的排查记录](https://github.com/laobamac/SimpleBCM/issues/17) |
| 进入系统但板载音频或无线没有识别 | 按 [VERIFY.md](VERIFY.md) 分别核对 SimpleHDA、SimpleBCM 的加载和对应设备，再单项调整 |

每次只改一项并记录结果，便于确认是磁盘、引导、显卡输出还是设备驱动的问题。

## 7. 把 EFI 迁移到内置系统盘

1. 从 U 盘进入 Tahoe，确认版本、键鼠和显示正常，并成功重启再进入桌面一次。用 `diskutil list internal physical` 找到安装 Tahoe 的内置物理盘及其 EFI 分区编号。
2. 按第 3 节的方法挂载该 EFI 分区。备份里面现有的 `EFI` 目录，再将 U 盘中已验证的 `EFI/BOOT` 和 `EFI/OC` 复制到这里，保留 `EFI/Microsoft` 等其他系统的引导目录。
3. 关机拔掉 U 盘，按 **F11** 选择内置盘的 UEFI 项，再进 **Tahoe** 一次。内置引导有问题时，插回安装 U 盘，从 U 盘的 OpenCore 选择内置 **Tahoe** 进入系统检查。

若以后要换回 Ventura，需要重新安装 Ventura，使用对应的原 EFI，再从备份恢复个人文件。
