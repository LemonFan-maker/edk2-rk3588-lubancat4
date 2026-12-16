# 鲁班猫4 (RK3588S) UEFI 固件移植

这是野火鲁班猫4 (LubanCat 4) 开发板的 UEFI 固件移植项目，基于 `edk2-porting` 社区代码，目标是为标准 AArch64 操作系统提供可用的引导支持，例如 Windows on ARM 与 Ubuntu Server。

固件本身负责平台初始化与引导，操作系统内的硬件支持取决于内核与驱动。镜像同时内置 Vendor 与 Mainline 两套设备树：Vendor 面向 Rockchip SDK 6.1 内核，Mainline 面向上游 6.10 及以上内核，默认使用 Mainline。可在 UEFI Setup 的 ACPI / Device Tree 页面切换，详见下文设备树选择一节。

详细的部署流程请参考文章[给鲁班猫 4 移植一个 UEFI 进来有多享受](https://posts.orionisli.com/2025/12/16/RK3588S移植UEFI实战指北/)。

## 分支说明

仓库目前有两个分支，用途不同：

| 分支 | 用途 | 与另一分支的差异 |
| :--- | :--- | :--- |
| master | 主分支，常规 UEFI 固件，CI 构建与发布以此为准 | 不包含 XNU/AMP Wi-Fi 专用改动 |
| amp-wifi | 面向 HakiOS/XNU 的 AMP Wi-Fi 开发分支 | 基于最新 master 额外包含 1 个 Mali-G610 预初始化提交 |

amp-wifi 以 master 为基础，额外改动是在 ExitBootServices 前完成 Mali-G610 的上电、选频与复位释放。XNU 的 g610 驱动要求交接时 GPU 区块已经上电，否则读取关闭区块的寄存器会挂起总线，因此这项改动暂未合入 master。

普通引导场景请使用 master。只有参与 XNU/AMP Wi-Fi 开发时才需要 amp-wifi。常规推送构建只在 master 上触发，向 amp-wifi 推送不会产生自动构建镜像。

## 核心特性与适配情况

| 模块 | 状态 | 详细信息 |
| :--- | :--- | :--- |
| SoC | 匹配 | Rockchip RK3588S，Linux 下 CPU 调频（policy0–policy6）正常 |
| 内存 | 正常 | 识别并使用全部 16GB LPDDR4X，四通道 |
| PMIC | 稳定 | RK806/RK860x 电压轨配置与 DTS 一致，启动稳定 |
| 存储 | 正常 | eMMC 与 TF 卡 (SDHCI) 驱动工作正常 |
| 显示 | 正常 | UEFI 阶段 HDMI 与启动 Logo 输出正常 |
| 网络 | 部分正常 | GMAC1 (RTL8211F) 百兆传输稳定，千兆链路震荡问题仍在排查 |
| USB | 正常 | USB 2.0 与 USB 3.0 Host 接口供电和驱动正常 |
| PCIe / mini-PCIe | 正常 | PCIe 链路连接正常，mini-PCIe Wi-Fi 网卡模块可用 |
| I2C/RTC | 正常 | 解决 I2C Timeout 报错，HYM8563 RTC 时钟总线修正至 I2C0 |
| TF-A / OP-TEE | 正常 | 默认 `--open-tfa 0`（Rockchip BL31 v1.47 + BL32 v1.17），支持 OP-TEE 与 DMC 变频 |
| 设备树 | 双 DTB | Vendor 与 Mainline 同时打包，Setup 可切换，默认 Mainline |
| GPU | 预初始化 | 仅 amp-wifi 分支：ExitBootServices 前完成 Mali-G610 上电、选频与复位释放 |
| 温控与风扇 | 启用 | TSADC 通道 0 与 PWM0 组成 ACPI 闭环，四档调速，95 摄氏度关机 |
| ACPI/SMBIOS | 启用 | ACPI 表与 SMBIOS (CPU/RAM/Board Info) 正常加载 |

## 编译环境准备

需要一个支持 AArch64 交叉编译的 Linux 环境，Arch Linux、Ubuntu 22.04、24.04、26.04 等均可，`build.sh` 会自动探测编译器选项并追加 TF-A 与 BaseTools 兼容参数，我们在测试的时候兼容鲁班猫的 BSP GCC 10.3 以及 Arch Linux 的 GCC 16 工具链，若出现编译问题请及时提 Issue。

### 安装依赖

```bash
sudo apt update
sudo apt-get install -y \
    acpica-tools \
    binutils-aarch64-linux-gnu \
    build-essential \
    device-tree-compiler \
    gettext \
    git \
    gcc-aarch64-linux-gnu \
    libc6-dev-arm64-cross \
    python3 \
    python3-pyelftools \
    uuid-dev
```

### 配置仓库

如果从本仓库克隆，请确保所有子模块都被正确拉取：

```bash
git clone https://github.com/LemonFan-maker/edk2-rk3588-lubancat4.git
cd edk2-rk3588-lubancat4
git submodule update --init --recursive
```

克隆后默认检出 master。如需 XNU/AMP Wi-Fi 相关改动，执行 `git checkout amp-wifi`。

## 固件编译指南

使用仓库自带的 `build.sh` 脚本进行编译，设备标识符为 `lbc-4`。脚本默认使用 `--open-tfa 0`（基于 `misc/rkbin` 的 Rockchip BL31 v1.47 与 OP-TEE BL32 v1.17，可在 Linux 下完整启用 OP-TEE 与 DMC 内存调频，若设置为 1，则默认LPDDR4X内存为2112MHz，运行在最高频率底下）。

```bash
# 编译 DEBUG 版本（默认 --open-tfa 0），推荐用于首次测试和调试
./build.sh -d lbc-4 -r DEBUG

# 编译 RELEASE 版本，体积更小
./build.sh -d lbc-4 -r RELEASE

# 可选：指定树外输出目录，或切换为全开源 TF-A（当前缺少 OP-TEE 与 DMC 变频支持）
./build.sh -d lbc-4 -r RELEASE -o /path/to/outdir --open-tfa 1
```

编译成功后，构建产物会输出到 `-o` 指定的目录（默认当前仓库根目录）：

```text
RK3588_NOR_FLASH.img   # 完整 8MB 固件镜像（含 GPT、idblock 与 FIT）
lbc-4_EFI.itb          # FIT 镜像（位于 0x100000 偏移，可单独升级以保留 NVRAM）
idblock.bin            # DDR + rk3588_spl_v1.12.bin 引导块
MiniLoaderAll.bin      # USB MaskROM Loader（仅在 x86_64 主机上自动生成）
```

## 设备树选择

固件在同一镜像中打包了两套 DTB，由 UEFI 变量 `FdtCompatMode` 决定向操作系统暴露哪一套：

| 模式 | 适用内核 | 说明 |
| :--- | :--- | :--- |
| Vendor | Rockchip SDK 6.1 | 保留 rknpu、rkvdec、rkvenc、rkisp 及 HDMI0/DP0 等厂商节点（已补齐 `rkvenc` 电源轨） |
| Mainline | 上游 6.10 及以上 | 默认模式，含上游节点命名、`rgmii-id`、USB-C PD/DP、NPU、PWM 风扇与 PCIe Wi-Fi 配置 |

切换方法：启动时按 ESC 或 F2 进入 UEFI Setup，依次进入 ACPI / Device Tree、Device Tree Configuration、Compatibility Mode。Config Table Mode 需要包含 Device Tree，默认值为 Both。该选项带 RESET_REQUIRED 标记，修改后需要重启生效。

设备树只在 Device Tree 模式下使用。Windows 等仅使用 ACPI 的系统不受该选项影响。若引导程序自行提供设备树，例如 GRUB 的 `devicetree` 命令，固件 DTB 会被覆盖。

## 烧录与启动

首次测试强烈建议使用 TF 卡，不会影响板载 eMMC 中的系统。

### 启动优先级警告

如果板载 eMMC 中已经存在 Linux 或 Android 系统，即已刷入 rootfs、boot 和 uboot 分区，MaskROM 会优先从 eMMC 启动。为确保从 TF 卡启动，必须先擦除 eMMC 中的 uboot 分区。

### USB 与 MaskROM 烧录

如果选择通过 USB 线刷入 `RK3588_NOR_FLASH.img`：

1. 按住 MaskROM 键上电，进入 MaskROM 模式。
2. 下载 `MiniLoaderAll.bin` Loader 文件，再进行后续写入（`x86_64` 主机编译时会自动在输出目录生成该文件）：

```bash
sudo rkdeveloptool db MiniLoaderAll.bin
```

3. 烧录完整固件，或仅更新 `lbc-4_EFI.itb`：

```bash
# 全量写入（会重置 0x7C0000 处的 UEFI NVRAM 变量区）
sudo rkdeveloptool wl 0 RK3588_NOR_FLASH.img

# 若已刷入过本固件，仅升级 FIT 镜像以保留当前 UEFI 启动项与变量：
sudo rkdeveloptool wl 0x800 lbc-4_EFI.itb
```

### 状态锁定警告

刷入本 UEFI 固件后，如果再次尝试通过软件命令进入 Loader 模式，例如 `rkdeveloptool rd 3`，设备不会进入 Loader 状态，而是直接回退到 MaskROM 模式。这意味着刷入 UEFI 后，如需再次使用 `rkdeveloptool` 刷写，必须通过硬件按键操作进入 MaskROM 模式。

### TF 卡烧录

这是最安全的方法，不会影响板载 eMMC 里的系统。

1. 确认 TF 卡在 Linux 下的设备名，例如 `/dev/sda`，务必小心确认。
2. 执行写入：

```bash
sudo dd if=RK3588_NOR_FLASH.img of=/dev/sda bs=1M status=progress conv=fsync
```

### 启动流程

1. 将 USB 转 TTL 串口线连接到 Debug Port，波特率设为 1500000。
2. 插入烧录好的 TF 卡，按住 Recovery 键，插入 Type-C 供电，保持 3 到 5 秒后松开。
3. 观察串口日志，出现 UEFI firmware 与 Shell (F1) 提示即为成功。

### 引导系统测试

启动 Ubuntu 22.04 ARM64 Server 时需要在 GRUB 界面按 `e` 修改启动参数，将原有的 console 参数替换为：

```text
console=ttyS2 1500000n8 earlycon=uart8250,mmio32,0xfeb50000 acpi=force
```

## 已知问题与待办事项

### 待办与待排查项

- **Ethernet 1Gbps 链路稳定性**：`100Mbps/Full` 下实测接收 `925 MB` 零丢包（约 `11.8 MB/s`），但当前环境下 `1Gbps` 链路存在高频上下线震荡，尚待进一步排查网线、对端端口及 DTB / PHY 配置因素。
- **未专项验证的板载外设**：40-Pin GPIO 扩展接口、Type-C DP/OTG 切换及 ES8388 音频输入输出未在本仓库做全量专项回归测试（进入 Linux 后主要取决于所用内核与设备树）。

### 已知残留问题

TFTP Assert：日志中可能出现 `ASSERT_EFI_ERROR (Status = Not Found)`，这是 TftpDynamicCommand 找不到网络连接所致，属于正常现象，不影响启动。

FTW/NVRAM Corruption：首次启动时出现的 `Firmware Volume for Variable Store is corrupted` 错误是正常的，系统会自动修复。

烧录失败：在 Linux 环境下执行 `rkdeveloptool db` 时可能遇到以下报错并导致设备断开连接，VID 为 0x350b：

```text
Creating Comm Object failed!
```

大概率是因为没有足够的权限操作 USB 节点，可使用 `sudo chmod 777 -R /dev/bus/usb` 解决。

## 实验性功能：USB Mass Storage Mode

该功能把板载 eMMC 通过 USB-C 以 U 盘形式暴露给主机，代码位于 `Silicon/Rockchip/Applications/MassStorageMode`，默认不编译。启用需要同时修改三处：

1. `LubanCat4.dsc.inc` 中将 `PcdMassStorageModeSupported` 设为 TRUE。
2. `LubanCat4.dsc.inc` 的 Components.common 中取消 `MassStorageMode.inf` 的注释。
3. `LubanCat4.Modules.fdf.inc` 中取消 `MassStorageMode.inf` 的注释。

启用后启动页会显示 Mass Storage (F5)。该功能默认关闭，尚未纳入常规验证。

## 重大更新历史

### 2026/11/12

镜像同时携带 Vendor 与 Mainline 设备树，Setup 可选择，默认 Mainline。PWM0 风扇改为 TSADC 闭环 ACPI 温控，四档调速，95 摄氏度关机。amp-wifi 分支新增 Mali-G610 预初始化，在 ExitBootServices 前完成 GPU 上电、选频与复位释放，该改动尚未合入 master。新增 USB Mass Storage Mode，默认由 PCD 关闭。修正 RK3588 GPIO pinconf 位宽与 SMT 寄存器布局。适配 GCC 16 主机工具链。

### 2026/9/7

目前内核已经进入主线 7.3-rc1，但 NPU 和 PWM 风扇调速的 patch 由于提交较晚，没有赶上 7.3 的补丁提交，大概需要等到 10 月份 7.4 内核的提交之后一起进行合并。基本功能已经实现，如果不在意 NPU 和 PWM 调速，可以选择尝试。

已经解决 Windows 11 24H2 启动提示 inaccessible_boot_device 的问题，后续更新 UEFI。WoR 驱动的实现也基本完毕，准备开源。由于部署 Windows 过于困难，暂时不开源部署教程。

### 2026/7/7

已经向 Linux 主线提出将鲁班猫4的设备树合入主线的请求。项目状态为编译成功，启动并进入 UEFI Shell 或 BIOS Setup。请不要尝试使用这个项目引导启动 Windows 系统，因为驱动问题导致无法识别 eMMC，或者出现 inaccessible_boot_device。我会在鲁班猫4合入主线之后着手开始 Windows 驱动的开发，争取在 9 月之前实现 WoR 驱动的正常使用。

## 许可证与鸣谢

本项目主要基于 `edk2-porting` 社区的 RK3588 移植成果。

- EDK2 核心：TianoCore、Linaro、ARM
- 许可证：本项目遵循 BSD-2-Clause 许可证

欢迎提出 Issue 或 Pull Request，共同完善鲁班猫4的 UEFI 固件。
