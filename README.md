# HP EliteDesk 800 G4 DM · OpenCore EFI（i3-8100T / UHD 630）

适用于 **HP EliteDesk 800 G4 DM** 迷你主机、**i3-8100T（4C4T / 35W）**、纯核显
**UHD Graphics 630** 的 OpenCore 配置，已在 **macOS 13.7.8 (Ventura)** 下测试可用。

> ⚠️ 本仓库里的 `config.plist` 已把 SMBIOS 三码替换为占位符，**下载后必须自己生成三码**，
> 否则无法登录 iCloud / iMessage / App Store。生成方法见下方。

## 硬件与系统

| 项目 | 内容 |
| --- | --- |
| 机型 | HP EliteDesk 800 G4 DM |
| CPU | Intel Core i3-8100T（4 核 4 线程，35W） |
| 核显 | Intel UHD Graphics 630 |
| 有线网卡 | Intel I219-LM（`IntelMausi`） |
| 声卡 | Realtek ALC，layout-id `20` |
| 存储 | NVMe / SATA 均可 |
| 系统 | macOS 13.7.8 Ventura |
| 引导 | OpenCore，`LauncherOption = Full` |
| SMBIOS | `iMac19,1` |
| 启动参数 | `alcid=20 rtcfx_exclude=58-59,B0-B3,D0-DF` |

## 目录结构

```
EFI/
├── BOOT/
│   └── bootx64.efi
└── OC/
    ├── ACPI/
    │   ├── SSDT-AWAC.aml
    │   ├── SSDT-EC-USBX-DESKTOP.aml
    │   ├── SSDT-GPRW.aml
    │   ├── SSDT-PLUG.aml
    │   └── SSDT-PMC.aml
    ├── Drivers/
    │   ├── OpenRuntime.efi
    │   ├── OpenCanopy.efi
    │   ├── HfsPlus.efi
    │   ├── apfs_aligned.efi
    │   └── ResetNvramEntry.efi
    ├── Kexts/
    ├── Resources/          # OpenCanopy 主题资源
    ├── Tools/
    │   └── OpenShell.efi
    ├── config.plist
    └── OpenCore.efi
```

## Kext 清单

| Kext | 版本 | 说明 |
| --- | --- | --- |
| Lilu | 1.7.3 | 补丁注入框架 |
| VirtualSMC | 1.3.8 | SMC 模拟 |
| SMCProcessor | 1.3.8 | CPU 温度 / 传感器 |
| SMCSuperIO | 1.3.8 | 风扇 / 电压监控 |
| WhateverGreen | 1.7.1 | 核显帧缓冲修补 |
| AppleALC | 1.9.8 | 声卡，layout-id 20 |
| CtlnaAHCIPort | 341.0.2 | 第三方 SATA 控制器 |
| IntelMausi | 1.0.9 | Intel 有线网卡 |
| XHCI-unsupported | 0.9.2 | 非原生 USB 控制器 |
| USBToolBox | 1.0 | USB 定制框架 |
| UTBMap | 1.1 | 本机 USB 端口映射 |
| RTCMemoryFixup | 1.0.8 | RTC 内存冲突修补 |
| IO80211FamilyLegacy | 12.0 | Ventura 下 BCM 无线网卡 |
| IOSkywalkFamily | 1.0 | 配合上者 |
| AirportBrcmFixup | 2.2.1 | Broadcom 无线网卡修补 |
| BlueToolFixup | 2.7.2 | 蓝牙修补 |
| BrcmFirmwareData | 2.7.2 | 蓝牙固件 |
| BrcmPatchRAM3 | 2.7.2 | 蓝牙固件上传 |

以下 3 个 kext 已放入 `Kexts/` 但**在 config 中禁用**，按需启用：

- `AMFIPass.kext` — 需要关闭 AMFI 时配合 `-amfipassbeta`
- `USBInjectAll.kext` — 旧式 USB 注入，已有 `UTBMap` 时不需要
- `NVMeFix.kext` — NVMe 电源管理，本机 SSD 原生正常时可不用

## 核显配置

`DeviceProperties → Add → PciRoot(0x0)/Pci(0x2,0x0)`：

| 键 | 值 | Base64 |
| --- | --- | --- |
| `AAPL,ig-platform-id` | `07009B3E` | `BwCbPg==` |
| `device-id` | `9B3E0000` | `mz4AAA==` |
| `framebuffer-patch-enable` | `01000000` | `AQAAAA==` |
| `framebuffer-fbmem` | `00009000`（9MB） | `AACQAA==` |
| `framebuffer-unifiedmem` | `00000080`（2GB） | `AAAAgA==` |

## 使用前必做：生成自己的三码

`config.plist` 中的三码是占位符：

```text
SystemSerialNumber = C02XXXXXXXXX
MLB                = C02XXXXXXXXXXXXXXX
SystemUUID         = 00000000-0000-0000-0000-000000000000
ROM                = 000000000000
```

三种方式任选：

1. **OCAT（OpenCore Auxiliary Tools）**：打开 `config.plist` → `PlatformInfo` →
   机型选 `iMac19,1` → 点「生成」→ 保存。
2. **GenSMBIOS**（mac 上）：

   ```bash
   ./GenSMBIOS.command
   # 选 2) Generate SMBIOS
   # 输入 iMac19,1
   ```

3. 手动填：序列号需符合 Apple 校验规则，`MLB` 与序列号对应，`ROM` 填本机有线网卡 MAC 的 6 字节。

生成后，`ROM` 在 XML 里是 Base64，例如 MAC `11:22:33:44:55:66` → `<data>ESIzRFVm</data>`。

改完三码后建议：先在 OpenCore 里 `Reset NVRAM`，再进系统登录 iCloud。

## 安装 / 恢复步骤

1. 挂载 EFI 分区：

   ```bash
   diskutil list
   sudo diskutil mount disk0s1
   ```

2. 备份现有 EFI：

   ```bash
   cp -R /Volumes/EFI/EFI ~/Desktop/EFI-backup
   ```

3. 把本仓库的 `EFI/OC` 和 `EFI/BOOT/bootx64.efi` 覆盖进去。
4. 生成三码（见上）。
5. 重启 → 进 OpenCore → 选 macOS。

## BIOS 建议设置

| 项目 | 设置 |
| --- | --- |
| Secure Boot | Disabled |
| Fast Boot | Disabled |
| VT-d | Disabled（或用 `DisableIoMapper`） |
| CFG Lock | Unlock（或用 `AppleXcpmCfgLock`） |
| 核显显存 | 64MB 或以上 |
| 启动模式 | UEFI Only |
| Serial / Parallel Port | Disabled |

## 已知注意点

- 本配置 `SecureBootModel = Disabled`、`ScanPolicy = 0`、`SIP` 全开（`csr-active-config = 00000000`）。
- `LauncherOption = Full` 需要 `UEFI → Quirks → RequestBootVarRouting = true`，
  首次启动后主板会多出一个指向 `EFI/OC/OpenCore.efi` 的启动项。
- 若要回退：`LauncherOption → Disabled`，再进 OpenCore 的 `Reset NVRAM` 清理。
- 更换 SMBIOS 机型后必须重新生成三码，否则 iCloud 相关功能会异常。

## 常见故障排查

### 1. 卡在 `[EB|#LOG:EXITBS:START]`

这是 OpenCore 交接前最常见的一处，基本都出在固件设置上。按顺序查：

1. BIOS 里 **CFG Lock** 未解锁，而 `AppleXcpmCfgLock` 没开。本配置已设 `true`，所以更可能是下面三项。
2. **VT-d** 开着但 `DisableIoMapper` 关了。本配置已设 `true`。
3. **Above 4G Decoding** 在 BIOS 里被关掉。800 G4 DM 的 BIOS 里叫 `Above 4G Decoding` 或 `Above 4GB MMIO`，需要开启。
4. **Secure Boot**、**Fast Boot**、**Legacy Support** 没关干净。

如果开了 `ProvideCurrentCpuInfo`，8 代 U 上反而会出问题，本配置保持 `false`。

### 2. 进度条走到一半黑屏 / 花屏

核显 platform-id 与 SMBIOS 不匹配。本机正确的组合是：

```text
iMac19,1  +  AAPL,ig-platform-id = 07009B3E
```

如果换过 SMBIOS，可以短期试 `00009B3E`（无帧缓冲）确认是否核显侧的问题。
另外确认 `WhateverGreen` 在 `Lilu` 之后加载，`framebuffer-patch-enable` 为 `01000000`。

### 3. 声卡没有声音

`alcid=20` 不一定适配每一块 ALC。按下面顺序试：

1. 修改 `boot-args` 里的 `alcid=`，候选值依次试 **11 → 13 → 21 → 23 → 69**。
2. 每次只改一个值，重启后到「系统设置 → 声音 → 输出」看有没有 `Internal Speakers`。
3. 如果列表里有设备但没声音，去「音频 MIDI 设置」把输出格式改成 44100Hz。

确认 `AppleALC` 已加载：

```bash
kextstat | grep -i applealc
```

### 4. WiFi 不工作（Broadcom 卡）

Ventura 上这套组合缺一不可，顺序也不能错：

1. `Kernel → Block` 里屏蔽系统自带的 `com.apple.iokit.IOSkywalkFamily`（本配置已添加）。
2. `IOSkywalkFamily.kext` 先加载，`IO80211FamilyLegacy.kext` 后加载。
3. `AirPortBrcmNIC.kext` 作为 `IO80211FamilyLegacy` 的 PlugIn 一起加载。
4. `AirportBrcmFixup.kext` 放在最后。

如果无线能连但**隔空投送、接力不可用**，检查 `AirPortBrcm4360_Injector` 是否被误启用，
新卡（94360 系列）应该只用 `AirPortBrcmNIC_Injector`。

### 5. 蓝牙打不开

顺序必须是：

```text
BlueToolFixup.kext → BrcmFirmwareData.kext → BrcmPatchRAM3.kext
```

顺序错了蓝牙会显示"不可用"而不是"关闭"。检查：

```bash
system_profiler SPBluetoothDataType | head -20
```

如果显示 `Firmware Not Loaded`，说明 `BrcmPatchRAM3` 没跑到，重点查顺序和 USB 端口。

### 6. USB 端口不全 / 插了没反应

本配置已用 `USBToolBox + UTBMap` 做端口映射，`XhciPortLimit` 已关闭（macOS 11 之后开了反而会出问题）。
`UTBMap.kext` 是按本机端口生成的，**换机箱前面板或改接线后需要重新映射**：

```bash
ioreg -p IOUSB -l -w 0 | grep -i "USB.*@"
```

只插一个设备测一个口，逐个确认。`XHCI-unsupported.kext` 保留即可。

### 7. 睡眠唤醒后黑屏 / 花屏

当前 `boot-args` 里没有 `igfxonln=1`。如果唤醒黑屏，先加回这一项：

```text
alcid=20 igfxonln=1 rtcfx_exclude=58-59,B0-B3,D0-DF
```

还不行的话：

- 确认 `RTCMemoryFixup` 的 `rtcfx_exclude` 范围（本机 `58-59,B0-B3,D0-DF`）覆盖了冲突区域
- BIOS 里关闭 `Wake on LAN`、`USB Wake from S4/S5`
- 试试 `darkwake=0`

### 8. 关机变重启

- BIOS 关掉 `Wake on LAN` 和所有 USB 唤醒项
- 在 `ACPI` 里加 `SSDT-PTSWAK` 或 `SSDT-FixShutdown`
- 确认 `FadtEnableReset`、`ResetLogoStatus` 保持 OpenCore 默认

### 9. iCloud / iMessage / App Store 登录失败

按顺序核对：

1. 三码是否已生成为真实值（本仓库是占位符，**必须替换**）。
2. `ROM` 是否填了本机有线网卡的 MAC（Base64 后的 6 字节），MAC 与 `en0` 一致。
3. 有线网卡是否内建：`ioreg -l | grep built-in`，`IntelMausi` 加载后应显示 `<"built-in"=Yes>`。
4. 换完三码后先在 OpenCore 里 `Reset NVRAM`，再登录。
5. 如果之前用别的方式登录过，先在系统里退出 Apple ID，重启后再登。

### 10. `LauncherOption = Full` 之后启动项消失

`Reset NVRAM` 会连带清掉 `LauncherOption` 注册的受保护启动项（这是官方设计）。
如果确实需要清 NVRAM，临时把 `LauncherOption` 改成 `Disabled` 再清，之后改回 `Full` 重启即可重新生成。

## 免责声明

配置文件按本机硬件调试，不同主板 BIOS 版本、不同网卡 / 声卡可能需要额外调整。
使用风险自负，建议操作前整盘备份。

## 参考

- [OpenCore 官方文档](https://dortania.github.io/OpenCore-Install-Guide/)
- [LauncherOption 说明](https://dortania.github.io/OpenCore-Post-Install/multiboot/bootstrap)
- [OpenCorePkg 发布页](https://github.com/acidanthera/OpenCorePkg/releases)
