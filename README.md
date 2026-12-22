# Hackintosh EFI — Intel i5-1240P + Intel Iris Xe (Alder Lake-P)

> 一份**真实使用中**的黑苹果 OpenCore EFI 分享仓库，尽量把本机的硬件、配置、驱动来源与适配情况写清楚，供有需要的人参考，也欢迎有能力的人继续完善。

- **系统**：macOS 26.7.4 (Tahoe, Build 25G429)
- **引导**：OpenCore（`OpenCore.efi` 构建日期 2026-09-27）
- **状态**：✅ 可正常安装并进入系统；⚠️ 日常使用体感偏卡（详见「已知问题」）
- **许可**：MIT（见 [LICENSE](LICENSE)）

> ⚠️ **使用前必读**：仓库里的 `config.plist` 已将本机 SMBIOS 信息（序列号 / MLB / SystemUUID / ROM）替换为占位符。**请自行用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成你自己的三码并替换**，不要使用他人的序列号。

---

## 1. 硬件配置

| 项目 | 详情 |
|---|---|
| 机型（SMBIOS） | `MacBookPro16,2` |
| CPU | 12th Gen Intel Core i5-1240P（Alder Lake-P，12 核） |
| 核显 | Intel Iris Xe Graphics（PCI ID `8086:46A6`） |
| 显存（系统报告） | 1536 MB（Dynamic，WhateverXe 下的正常值） |
| 内存 | 16 GB |
| 内屏 | 2560 × 1600（eDP） |
| 硬盘 | 512 GB NVMe（GUID 分区：EFI 209.7 MB + APFS） |
| 主板 | Dell（EFI 分区含 Dell BIOS Telemetry，属正常现象） |
| 无线网卡 | Intel（由 AirportItlwm 驱动，en0） |
| 蓝牙 | Intel（USB 传输，THIRD_PARTY_DONGLE） |
| 声卡 | 内建（SimpleHDA） |

> 注：本机为 Dell 笔记本。仓库已剔除原 EFI 分区里的 `Dell/BiosTelemetry` 目录（BIOS 遥测日志，与引导无关）。

## 2. 支持的系统版本

| macOS | 版本 | 结果 |
|---|---|---|
| macOS 26 (Tahoe) | 26.7.4 (25G429) | ✅ 当前使用中（本仓库即来源于此） |

> WhateverXe 官方要求 Tahoe **26.7 或更新**。macOS 27 起仅支持 Apple 芯片，**macOS 26 是 Intel 黑苹果的最后一站**。

## 3. 当前适配情况

### 3.1 核显（最关键）

**方案**：[WhateverXe](https://github.com/b00t0x/WhateverXe) `0.8.0`（Lilu 插件，走 `AppleIntelTGLCompat` 路线）+ [WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics) `0.4.1`（系统盘 pkg，不在 EFI 内）。

实测状态：

| 项目 | 状态 |
|---|---|
| 内屏显示（2560×1600） | ✅ 正常 |
| 图形加速 | ✅ 已启用 |
| Metal 支持 | **Metal 2**（这是 WhateverXe 的正常值，不是 Metal 3） |
| VRAM | 1536 MB（正常值） |
| 加速器实例 | `IOAccelerator = 2`、`IGAccelCommandQueue = 9`、`IGAccelSharedUserClient = 26`、`WhateverXeDataAccess = Yes` |
| GPU 驱动组件 | `/Library/GPUBundles/` 下 GLDriver / MTLDriver / VADriver / XeCompilerAdapter / XeOpenCL 齐全，`codesign` 校验通过 |
| 日常体感 | ⚠️ **偏卡**（详见已知问题，未定论） |
| 睡眠/唤醒 | 未充分验证（WhateverXe 标注为实验性） |
| 外接显示 / HDMI / USB-C | 未验证 |
| FairPlay（Apple Music / Netflix / Apple TV+ 等） | ❌ 不支持（WhateverXe 已知限制） |

> 说明：本机 CPU 是 **i5-1240P（Alder Lake-P）**。WhateverXe 官方实测列表覆盖的是 Tiger Lake-U、Alder Lake-N/H/S、Raptor Lake-U，Alder Lake-P 属于「预期可用、未在硬件上测试」一档。社区里 Alder Lake-P 的案例多数需要本地改源码编译才成功。如果你也卡，欢迎在 Issue 里补充你的机型与现象。

### 3.2 其他驱动

| 功能 | 驱动 | 状态 |
|---|---|---|
| Wi-Fi | AirportItlwm 2.4.0 | ✅ 已加载，en0 正常工作 |
| 蓝牙 | IntelBluetoothFirmware 2.5.4 + IntelBTPatcher 2.5.4 + BlueToolFixup 2.7.3 | ✅ 已加载，蓝牙可开、可配对设备 |
| 声卡 | SimpleHDA 1.0.3 | ✅ 内建输出/麦克风/线路输入正常 |
| 电池 | SMCBatteryManager 1.3.9 + SMCDellSensors 1.3.9 | ✅ 电量/放电时间正常显示 |
| 触控板 / 键盘 | VoodooI2C 2.9.1 + VoodooI2CHID + VoodooPS2Controller 2.3.8 | ✅ 已加载 |
| 亮度 | SSDT-PNLF + BrightnessKeys | ✅ 已在 `boot-args`/SSDT 中配置 |
| USB | USBToolBox + UTBDefault + UTBMap + XHCI-unsupported | ✅ 已加载 |
| CPU 大小核拓扑 | CpuTopologyRebuild 2.0.2 + `revcpu=1 revpatch=cpuname` | ✅ 已加载 |
| SMC / 传感器 | VirtualSMC 1.3.9 + SMCProcessor + SMCSuperIO | ✅ 已加载 |
| 系统补丁基础 | Lilu 1.7.2 + RestrictEvents 1.1.7 + AMFIPass 1.4.1 | ✅ 已加载 |
| NVMe 电源管理 | NVMeFix 1.1.3 | ⏸️ 已在 EFI，但**未启用** |
| USB 网络共享 | HoRNDIS | ⏸️ 已在 EFI，但**未启用** |

> 以上「已加载」依据 `kextstat` 与系统信息实测；未逐项做压力测试，功能正常不代表没有边界问题。

## 4. EFI 目录结构

```
EFI/
├── Boot/
│   └── bootx64.efi
└── OC/
    ├── ACPI/        SSDT-EC / SSDT-PLUG-ALT-12 / SSDT-PNLF / SSDT-USBX / SSDT-XOSI
    ├── Drivers/     HfsPlus.efi / OpenRuntime.efi / ResetNvramEntry.efi
    ├── Kexts/       28 个 kext（含 4 个 WhateverXe 版本，见下表）
    ├── OpenCore.efi
    └── config.plist
```

## 5. Kext 来源与版本（开源署名）

### 5.1 已启用（config.plist 中 `Enabled = true`）

| Kext | 版本 | 上游仓库 | 作用 |
|---|---|---|---|
| Lilu | 1.7.2 | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | 内核补丁基础框架 |
| VirtualSMC | 1.3.9 | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | SMC 模拟 |
| SMCProcessor | 1.3.9 | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | CPU 传感器 |
| SMCSuperIO | 1.3.9 | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | 风扇/IO 监控 |
| SMCBatteryManager | 1.3.9 | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | 电池管理 |
| SMCDellSensors | 1.3.9 | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | Dell 传感器 |
| WhateverXe | 0.8.0 | [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) | **Intel Xe 核显驱动（关键）** |
| RestrictEvents | 1.1.7 | [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents) | 屏蔽不兼容提示 / CPU 名称定制 |
| CpuTopologyRebuild | 2.0.2 | [b00t0x/CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild) | 12 代大小核拓扑修正 |
| AMFIPass | 1.4.1 | [dhinakg/AMFIPass](https://github.com/dhinakg/AMFIPass) | AMFI 相关补丁 |
| AirportItlwm | 2.4.0 | [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm) | Intel 无线网卡 |
| IntelBluetoothFirmware | 2.5.4 | [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) | Intel 蓝牙固件 |
| IntelBTPatcher | 2.5.4 | [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) | 蓝牙补丁 |
| BlueToolFixup | 2.7.3 | [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) | macOS 12+ 蓝牙修复 |
| SimpleHDA | 1.0.3 | [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA) | 声卡驱动 |
| BrightnessKeys | — | [acidanthera/BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) | 亮度快捷键 |
| VoodooPS2Controller | 2.3.8 | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) | PS2 键盘/触控板（含 Keyboard / Mouse / Trackpad 子插件） |
| VoodooI2C | 2.9.1 | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | I2C 触控板（含 VoodooGPIO / VoodooI2CServices / VoodooInput 子插件） |
| VoodooI2CHID | 1.0 | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | HID over I2C |
| USBToolBox | 1.2.0 | [USBToolBox/kext](https://github.com/USBToolBox/kext) | USB 定制基础 |
| UTBDefault | 1.0 | [USBToolBox/kext](https://github.com/USBToolBox/kext) | USB 默认注入 |
| UTBMap | 1.1 | [USBToolBox/tool](https://github.com/USBToolBox/tool) | 本机 USB 端口映射（由 USBToolBox 生成） |
| XHCI-unsupported | 0.9.2 | [RehabMan/OS-X-USB-Inject-All](https://github.com/RehabMan/OS-X-USB-Inject-All) | 不支持的 XHCI 控制器 |

### 5.2 已放进 EFI 但未启用

| Kext | 版本 | 上游仓库 | 说明 |
|---|---|---|---|
| NVMeFix | 1.1.3 | [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix) | `Enabled = false`，本机未启用 |
| HoRNDIS | — | [jwise/HoRNDIS](https://github.com/jwise/HoRNDIS) | `Enabled = false`，USB 网络共享备用 |

### 5.3 备用 / 试验过的 WhateverXe 版本（未启用）

本机在调试核显期间保留了多个版本，均**未在 `config.plist` 中启用**，仅作备份：

| 目录名 | 版本 | 上游 |
|---|---|---|
| `WhateverXe.kext` | **0.8.0（当前启用）** | [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) |
| `WhateverXe-070.kext` | 0.7.0 | [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) |
| `WhateverXe-082.kext` | 0.8.2 | [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) |
| `WhateverXe-fork.kext` | 0.6.0 | 社区分支（基于 b00t0x/WhateverXe 0.6.0） |

> 注意：WhateverXe **不能与 WhateverGreen 同时启用**。本仓库不含 WhateverGreen。

### 5.4 ACPI 与 Drivers

| 文件 | 来源 |
|---|---|
| `SSDT-EC.aml` / `SSDT-USBX.aml` / `SSDT-PLUG-ALT-12.aml` / `SSDT-PNLF.aml` / `SSDT-XOSI.aml` | 社区常见模板，参考 [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) 与 [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) Docs |
| `OpenRuntime.efi` / `ResetNvramEntry.efi` | [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) |
| `HfsPlus.efi` | [acidanthera/OcBinaryData](https://github.com/acidanthera/OcBinaryData) |
| `bootx64.efi` / `OpenCore.efi` | [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) |

> ⚠️ `WhateverXe Graphics` 是**安装到系统盘 `/Library` 的 pkg**（重建 AuxKC），不在 EFI 里。请在进入系统后从 [b00t0x/WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics) 下载并安装与 WhateverXe 版本配套的 pkg，装完重启。
> 本机实测组合：WhateverXe `0.8.0` + WhateverXe Graphics `0.4.1`。官方 0.8.0 配套的 Graphics 版本为 0.4.5/0.4.6，两者存在版本错配，升级时请按官方说明成对更新。

## 6. 关键配置（config.plist）

### boot-args

```
-v -allow3d -disablegfxfirmware keepsyms=1 debug=0x100 -no_compat_check -vi2c-force-polling -ibtcompatbeta shdaid=15 revcpu=1 revpatch=cpuname
```

- `-allow3d -disablegfxfirmware`：WhateverXe 必需
- `-vi2c-force-polling`：VoodooI2C 轮询模式
- `-ibtcompatbeta` / `revpatch=cpuname` 等：Intel 蓝牙与 CPU 名称相关

### 其他

| 项 | 值 |
|---|---|
| `csr-active-config` | `03080000`（NVRAM 实际值，SIP 自定义关闭） |
| `SecureBootModel` | `Disabled` |
| `Vault` | `Optional` |
| `ScanPolicy` | `0` |
| `LauncherOption` | `Disabled`（需 BIOS 手动设第一启动项） |
| `PickerMode` | `Builtin` |
| `HideAuxiliary` | `false` |
| SMBIOS | `MacBookPro16,2`（序列号/MLB/UUID/ROM 已脱敏为占位符） |
| DeviceProperties | `PciRoot(0x0)/Pci(0x2,0x0)`：`model = Intel Iris Xe Graphics`、`built-in`、`hda-gfx = onboard-1`、`AAPL,slot-name = built-in`、`AAPL,backlight-control` |

## 7. 已知问题 / 待完善（欢迎 PR）

1. **日常体感偏卡（用户反馈，未定论）**
   - 开机初期负载很高（4 分钟时 load average ≈ 54，WindowServer ≈ 110%、`MTLCompilerService` ×2 各 ≈ 77%、Spotlight 索引 mds/mds_stores ≈ 67%），约 1.5 小时后回落至 3 ~ 6。
   - 已确认 GPU 加速实例存在（见 3.1），`Metal 2` 与 `1536 MB VRAM` 均属 WhateverXe 的正常值，**并非**驱动未加载。
   - 怀疑仍与 Xe 核显驱动（WhateverXe 0.8.0，Alder Lake-P 非官方实测平台）有关，但无确凿证据，留待有能力者继续排查。
   - 可尝试方向：升级 WhateverXe 到 0.9.0 + WhateverXe Graphics 0.4.6（0.8.4/0.8.5 修复过「内屏可用但 Metal / 视频硬解不可用」），或调整 DVMT；注意任何改动前做好备份。
2. **睡眠/唤醒**：WhateverXe 标注为实验性；本机未验证。当前 `hibernatemode = 3`（睡眠写盘），社区常用 `pmset -a hibernatemode 0` 规避问题，未在本机应用。
3. **外接显示器 / HDMI / USB-C**：未验证。
4. **FairPlay 播放**：WhateverXe 不支持（Apple Music / Netflix / Apple TV+ 等）。
5. **Alder Lake-P 属于官方「预期可用未实测」**：不同机型可能遇到不同问题，需本地改源码编译的情况在社区中较常见。

## 8. 使用说明

1. 先备份你现有的 EFI 分区。
2. 把本仓库的 `EFI/` 放进 EFI 分区根目录（即 `EFI/OC/...`、`EFI/Boot/...`）。
3. 用 GenSMBIOS 生成 `MacBookPro16,2` 的序列号 / MLB / SystemUUID / ROM，填入 `config.plist` 的 `PlatformInfo → Generic`（替换占位符 `C02XXXXXXXXX` / `XXXXXXXXXXXXXXXXX` / 全零 UUID / `112233445566`）。
4. BIOS 建议：UEFI 模式；关闭 Secure Boot；**DVMT Pre-Allocated 设为 96 MB**（若固件固定 60 MB，需按官方 README 加 `-igfxdvmt` 与 framebuffer 属性）；将内置硬盘设为第一启动项（本仓库 `LauncherOption = Disabled`）。
5. 首次启动可保留 `-v` 查看日志。若黑屏/无法引导，请用原有的 U 盘 EFI 引导，不要直接覆盖。

## 9. 免责声明

黑苹果属非官方行为，**使用本仓库的风险由使用者自行承担**。本仓库内容来自本人实际使用中的配置，不保证适合你的机型；所有第三方驱动与工具版权归各自作者所有，请遵守其许可协议。

## 10. 致谢

感谢以下开源项目与作者（排名不分先后）：
[OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)、[Lilu](https://github.com/acidanthera/Lilu)、[VirtualSMC](https://github.com/acidanthera/VirtualSMC)、[WhateverXe](https://github.com/b00t0x/WhateverXe)、[WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics)、[CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild)、[RestrictEvents](https://github.com/acidanthera/RestrictEvents)、[AMFIPass](https://github.com/dhinakg/AMFIPass)、[AirportItlwm](https://github.com/OpenIntelWireless/itlwm)、[IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware)、[BrcmPatchRAM / BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM)、[SimpleHDA](https://github.com/laobamac/SimpleHDA)、[BrightnessKeys](https://github.com/acidanthera/BrightnessKeys)、[VoodooPS2](https://github.com/acidanthera/VoodooPS2)、[VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)、[USBToolBox](https://github.com/USBToolBox/kext)、[XHCI-unsupported](https://github.com/RehabMan/OS-X-USB-Inject-All)、[NVMeFix](https://github.com/acidanthera/NVMeFix)、[HoRNDIS](https://github.com/jwise/HoRNDIS)、[OcBinaryData](https://github.com/acidanthera/OcBinaryData)、[Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)。

## 11. 许可证

[MIT](LICENSE) — 可自由使用、修改、分发，保留版权与许可声明即可。仓库内第三方 kext / EFI 文件沿用其原有许可。
