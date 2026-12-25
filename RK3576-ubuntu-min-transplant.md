# RK3576 Ubuntu 最小系统：从通用 SDK 提取移植

本文说明如何从鲁班猫通用 SDK 目录 `F:\eis camera\fw linux` 提取最小系统所需文件，移植到 `F:\eis camera\fw eis cam`，做成这块 EIS 相机板的 RK3576 Ubuntu 最小工程。

当前阶段目标只有一件事：板子从 eMMC 冷启动，UART0 打出日志，进入 Ubuntu 22.04 lite 的登录 shell。

摄像头预览、LVGL、屏幕、触摸、Wi-Fi、IMU 不进入这次移植。Ubuntu lite 不影响后续这些开发，只是这一阶段先不收。

## 1. 工程边界

最小系统包含：

1. Maskrom / USB 烧录通道
2. RK3576 DDR 初始化、SPL、BL31
3. U-Boot
4. Linux 6.1 内核
5. 本板最小 DTS
6. Ubuntu 22.04 lite 根文件系统
7. GPT 分区、打包脚本、交叉编译工具链、烧录工具

最小系统先不包含：

- `kernel-5.10`
- Debian 11 / Debian 12
- Ubuntu 20.04
- Ubuntu 桌面版 gnome / xfce
- IMX415、RKISP 用户态预览通路
- 2.4 寸 640x480 屏、ST7701、CST 触摸
- AIC8800D40
- BMI088
- 音频
- LVGL
- 鲁班猫 3 完整板级 DTS 和摄像头 overlay

## 2. 源目录和目标目录

| 角色 | 路径 |
|---|---|
| 通用 SDK 源 | `F:\eis camera\fw linux` |
| 最小工程目标 | `F:\eis camera\fw eis cam` |
| 硬件依据 | `F:\eis camera\hw\hw v02` |
| 板级约束 | `F:\eis camera\board skill\RK3576-board-requirements-TODO.md` |

源 SDK 是野火 LubanCat Linux Generic SDK，清单为 `lubancat_linux_generic.xml`。它同时覆盖多颗 SoC、多套内核和多套根文件系统，不能整包当作本项目工程。

本工程固定使用：

| 项目 | 选择 |
|---|---|
| SoC | RK3576 |
| 内核 | `kernel-6.1`，版本 6.1.99 |
| 根文件系统 | Ubuntu 22.04 lite |
| 启动介质 | eMMC 32 GB，`KLMBG2JETD-B041` |
| 内存 | LPDDR4X 4 GB，`CXDB5CCBM-MK-A` |
| 调试串口 | UART0 M0，1500000 8N1，3.3 V |
| 烧录口 | USB2 OTG0，Maskrom 由 `SARADC_IN0_BOOT` 拉低进入 |

## 3. 目标目录结构

移植完成后，`F:\eis camera\fw eis cam` 建议保持和 SDK 构建脚本兼容的布局：

```text
F:\eis camera\fw eis cam\
  rkbin\
  u-boot\
  kernel-6.1\
  ubuntu22.04\
  device\rockchip\
  prebuilts\gcc\linux-x86\aarch64\gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu\
  tools\
  lubancat-bin\
  build.sh
  Makefile
  rkflash.sh
  RK3576-ubuntu-min-transplant.md
```

`kernel-6.1` 这个目录名要保留。构建脚本会按 `RK_KERNEL_PREFERRED="6.1"` 去找 `kernel-6.1`，再链接成 `kernel`。

`build.sh`、`Makefile`、`rkflash.sh` 在原 SDK 里是指向 `device/rockchip/common/` 的链接。Windows 上直接复制这三个文件即可。

## 4. 需要提取的文件

下面按模块列出从 `F:\eis camera\fw linux` 拷到 `F:\eis camera\fw eis cam` 的内容。拷贝时保留相对路径。

### 4.1 启动固件 `rkbin`

整目录可先拷过来，构建脚本会按 ini 找文件。最小系统真正用到的是 RK3576 这些文件：

```text
rkbin\bin\rk35\rk3576_ddr_lp4_1560MHz_lp5_2736MHz_v1.09.bin
rkbin\bin\rk35\rk3576_spl_v1.07.bin
rkbin\bin\rk35\rk3576_usbplug_v1.04.bin
rkbin\bin\rk35\rk3576_boost_v1.02.bin
rkbin\bin\rk35\rk3576_bl31_v1.14.elf
rkbin\bin\rk35\rk3576_bl32_v1.05.bin
rkbin\RKBOOT\RK3576MINIALL.ini
rkbin\RKTRUST\RK3576TRUST.ini
rkbin\tools\ddrbin_tool.py
rkbin\tools\ddrbin_param.txt
rkbin\tools\ddrbin_tool_user_guide.txt
rkbin\tools\boot_merger
rkbin\tools\trust_merger
```

说明：

- 当前 SDK 里的 RK3576 DDR bin 是 `v1.09`。板级资料里曾以 `v1.13` 为底版做频点规划，移植后要以本工程实际使用的 bin 为准重新核对。
- 本板 DDR 是长鑫 `CXDB5CCBM-MK-A`，额定上限低于通用包默认的 2112 MHz。板级已确认的首版频点是 LPDDR4X FSP0/1/2/3 = 1560 / 528 / 1068 / 1320 MHz，`boot_fsp=0`，最高 3120 MT/s。
- `RK3576MINIALL.ini` 当前默认指向 `rk3576_ddr_lp4_1848MHz_lp5_2736MHz_v1.09.bin`。本板不能直接沿用这个默认高频，移植后要改成本板 DDR bin。
- SDK 里已有 `rk3576_ddr_lp4_1560MHz_lp5_2736MHz_v1.09.bin`，可作为降频起点，但仍要用 `ddrbin_tool.py` 按本板 1560 / 528 / 1068 / 1320 回读确认。

### 4.2 U-Boot

整目录拷贝：

```text
u-boot\
```

最小系统使用：

```text
u-boot\configs\rk3576_defconfig
u-boot\arch\arm\dts\rk3576.dtsi
u-boot\arch\arm\dts\rk3576-u-boot.dtsi
u-boot\arch\arm\dts\rk3576-evb.dts
```

`rk3576_defconfig` 已打开 RK3576、SPL、eMMC/SDHCI，调试串口基址是 `0x2ad40000`，波特率 1500000，和本板 UART0 规划一致。

U-Boot 里的 `rk3576-evb.dts` 只能作为启动参考。本板 eMMC、电源、串口脚位确认后，再改 U-Boot 设备树。

### 4.3 内核 `kernel-6.1`

整目录拷贝：

```text
kernel-6.1\
```

不要拷 `kernel-5.10`。`kernel-5.10` 没有 RK3576 设备树和 defconfig。

最小系统使用：

```text
kernel-6.1\arch\arm64\configs\lubancat_linux_rk3576_defconfig
kernel-6.1\arch\arm64\configs\rk3576.config
kernel-6.1\arch\arm64\boot\dts\rockchip\rk3576.dtsi
kernel-6.1\arch\arm64\boot\dts\rockchip\rk3576-linux.dtsi
kernel-6.1\arch\arm64\boot\dts\rockchip\rk3576-rk806.dtsi
kernel-6.1\arch\arm64\boot\dts\rockchip\rk3576-pinctrl.dtsi
```

`lubancat_linux_rk3576_defconfig` 已打开：

- `CONFIG_CPU_RK3576=y`
- eMMC：`CONFIG_MMC_SDHCI_OF_DWCMSHC=y`
- 串口控制台：`CONFIG_SERIAL_8250=y`、`CONFIG_FIQ_DEBUGGER_CONSOLE=y`

这份 defconfig 可以当最小系统内核配置底版。后续加相机和显示时，再打开 IMX415、DSI、触摸等选项。

Windows 下拷贝内核时，注意仓库里有 `aux.c` 这类 NTFS 保留名文件。Git 克隆源目录时已经用过 `core.protectNTFS=false`。普通资源管理器复制可能漏文件，建议用能保留这些文件的拷贝方式，并在拷完后核对：

```text
kernel-6.1\drivers\gpu\drm\nouveau\nvkm\subdev\i2c\aux.c
```

### 4.4 本板最小 DTS

不要把下面这些鲁班猫板级文件直接当成本板 DTS：

```text
kernel-6.1\arch\arm64\boot\dts\rockchip\rk3576-lubancat-generic.dts
kernel-6.1\arch\arm64\boot\dts\rockchip\rk3576-lubancat-3.dts
kernel-6.1\arch\arm64\boot\dts\rockchip\overlay\rk3576-lubancat-3-cam*-imx415-*.dts
```

它们可以留在 `kernel-6.1` 源码树里当参考，但本工程要新增自己的板级文件，例如：

```text
kernel-6.1\arch\arm64\boot\dts\rockchip\rk3576-eis-cam.dts
```

最小 DTS 至少描述：

- RK806S-5 电源和上电时序
- LPDDR4X
- eMMC，8-bit，VCC 3.3 V，VCCQ 1.8 V
- UART0 M0：TX `GPIO0_D4`，RX `GPIO0_D5`
- KEY2 / `SARADC_IN1`
- 启动相关的必要 GPIO

电源节点、IO 电压域、eMMC 脚位以 `hw v02` 原理图为准。

同时改 `kernel-6.1\arch\arm64\boot\dts\rockchip\Makefile`，把 `rk3576-eis-cam.dtb` 加进 `CONFIG_CPU_RK3576` 的编译列表。

### 4.5 Ubuntu 22.04 lite

整目录拷贝：

```text
ubuntu22.04\
```

最小系统只用 lite：

```text
ubuntu22.04\mk-base-ubuntu.sh
ubuntu22.04\mk-ubuntu-rootfs.sh
ubuntu22.04\overlay\
ubuntu22.04\overlay-firmware\
ubuntu22.04\packages\arm64\
ubuntu22.04\ubuntu-build-service\
ubuntu22.04\sources.list
ubuntu22.04\post-build.sh
```

构建时选择：

- `mk-base-ubuntu.sh`：`lite`
- `mk-ubuntu-rootfs.sh`：SoC 选 `rk3576`，目标选 `lite`

lite 会安装 RK3576 的 Mali、`camera_engine_rkaiq_rk3576`、RGA、MPP、`libdrm`。这些库先装上不影响最小系统登录，后续做相机页和 LVGL 时可以直接用。

不要拷：

```text
ubuntu20.04\
debian11\
debian12\
```

### 4.6 构建脚本和板级配置 `device/rockchip`

至少拷贝：

```text
device\rockchip\common\
device\rockchip\.chips\rk3576\
device\rockchip\Makefile
device\rockchip\build.sh
device\rockchip\rkflash.sh
```

如果 `device\rockchip` 根目录还有芯片选择脚本、`Kconfig` 一类入口文件，一并拷贝。其他 SoC 的 `.chips\rk3588`、`.chips\rk3566_rk3568` 等可以不拷。

从鲁班猫配置复制一份本板配置，不要直接改原文件名当最终配置：

源文件：

```text
device\rockchip\.chips\rk3576\LubanCat_rk3576_ubuntu_lite_defconfig
```

建议新建：

```text
device\rockchip\.chips\rk3576\eis_cam_rk3576_ubuntu_lite_defconfig
```

内容先保持 Ubuntu lite + kernel 6.1，再改成本板 DTS：

```text
RK_ROOTFS_SYSTEM_UBUNTU=y
RK_ROOTFS_TARGET_LITE=y
RK_ROOTFS_IMAGE="ubuntu-${RK_CHIP}-${RK_ROOTFS_TARGET}-rootfs.img"
# RK_WIFIBT is not set
RK_UBOOT_SPL=y
RK_KERNEL_PREFERRED="6.1"
RK_KERNEL_CFG="lubancat_linux_rk3576_defconfig"
RK_KERNEL_DTS_NAME="rk3576-eis-cam"
RK_KERNEL_EXTBOOT=y
# RK_RECOVERY is not set
RK_EXTRA_PARTITION_NUM=0
RK_PARAMETER="parameter-extboot.txt"
RK_USE_FIT_IMG=y
RK_PACKAGE_FILE_CUSTOM=y
RK_PACKAGE_FILE="package-file-extboot"
RK_PACKAGE_NAME="eis-cam-${RK_CHIP}-ubuntu22.04-lite"
```

同时保留这些 RK3576 打包文件：

```text
device\rockchip\.chips\rk3576\parameter-extboot.txt
device\rockchip\.chips\rk3576\package-file-extboot
device\rockchip\.chips\rk3576\boot.its
device\rockchip\.chips\rk3576\zboot.its
```

`parameter-extboot.txt` 当前分区是：

- `uboot`
- `boot`
- `rootfs`

这和最小系统匹配。`boot` 分区放内核和 DTB，`rootfs` 放 Ubuntu lite。

### 4.7 交叉编译工具链

只拷 aarch64 工具链：

```text
prebuilts\gcc\linux-x86\aarch64\gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu\
```

不要拷 32 位 ARM 工具链：

```text
prebuilts\gcc\linux-x86\arm\gcc-arm-10.3-2021.07-x86_64-arm-none-linux-gnueabihf\
```

### 4.8 打包和烧录工具

建议整目录拷贝 `tools\`。本机是 Windows，最小系统阶段至少要有：

```text
tools\windows\DriverAssitant_v5.13.zip
tools\windows\RKDevTool_Release_v3.36.zip
tools\windows\RKDevTool\RKDevTool_Release\RKDevTool.exe
tools\windows\RKDevTool\RKDevTool_Release\rk3576-config.cfg
tools\windows\upgrade_tool_v2.44.zip
tools\linux\Linux_Upgrade_Tool\
tools\linux\Linux_Pack_Firmware\rockdev\rk3576-package-file
tools\linux\Linux_Pack_Firmware\rockdev\rk3576-mkupdate.sh
```

Linux 编译主机用 `upgrade_tool` 和 pack 脚本。Windows 上用 RKDevTool 做 Maskrom / Loader 烧录。

### 4.9 首次启动 initrd

拷贝：

```text
lubancat-bin\initrd\arm64\initrd-6.1
lubancat-bin\README.md
```

鲁班猫说明里写了：预构建 initrd 只在初次启动时使用，之后由 `initramfs-tools` 生成新镜像替换。最小系统如果沿用 extboot 流程，需要这份 6.1 initrd。

### 4.10 顶层入口文件

从源目录拷贝：

```text
build.sh
Makefile
rkflash.sh
```

源文件实际内容来自：

```text
device\rockchip\common\scripts\build.sh
device\rockchip\common\Makefile
device\rockchip\common\scripts\rkflash.sh
```

## 5. 明确不提取的内容

```text
kernel-5.10\
debian11\
debian12\
ubuntu20.04\
prebuilts\gcc\linux-x86\arm\
.manifests\
.repo\
```

这些属于通用包的其他产品组合，不进入本最小工程。

`kernel-6.1` 源码树内部仍会带着其他 SoC 的驱动和 DTS。这一阶段不必手工删内核源码，只要构建时固定 RK3576、kernel 6.1、本板 DTS 即可。

## 6. 建议拷贝命令

在 Windows PowerShell 中执行。先确认目标目录存在。

```powershell
$src = "F:\eis camera\fw linux"
$dst = "F:\eis camera\fw eis cam"

New-Item -ItemType Directory -Force -Path $dst | Out-Null

$dirs = @(
  "rkbin",
  "u-boot",
  "kernel-6.1",
  "ubuntu22.04",
  "tools",
  "lubancat-bin",
  "prebuilts\gcc\linux-x86\aarch64\gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu",
  "device\rockchip\common",
  "device\rockchip\.chips\rk3576"
)

foreach ($d in $dirs) {
  $from = Join-Path $src $d
  $to = Join-Path $dst $d
  New-Item -ItemType Directory -Force -Path (Split-Path $to) | Out-Null
  robocopy $from $to /E /COPY:DAT /R:2 /W:2 /NFL /NDL /NP
  if ($LASTEXITCODE -ge 8) { throw "robocopy failed: $d exit=$LASTEXITCODE" }
}

Copy-Item "$src\device\rockchip\Makefile" "$dst\device\rockchip\Makefile" -Force
Copy-Item "$src\device\rockchip\build.sh" "$dst\device\rockchip\build.sh" -Force
Copy-Item "$src\device\rockchip\rkflash.sh" "$dst\device\rockchip\rkflash.sh" -Force
Copy-Item "$src\build.sh" "$dst\build.sh" -Force
Copy-Item "$src\Makefile" "$dst\Makefile" -Force
Copy-Item "$src\rkflash.sh" "$dst\rkflash.sh" -Force
```

`robocopy` 的退出码 0 到 7 都表示成功或仅有额外文件，大于等于 8 才是失败。

如果 `device\rockchip` 根目录还有构建入口文件，按第 4.6 节补拷。

## 7. 移植后必须改的本板项

文件拷过去之后，还不是本板最小系统。至少改这些：

1. 新建 `eis_cam_rk3576_ubuntu_lite_defconfig`，DTS 名改为 `rk3576-eis-cam`。
2. 按 `hw v02` 编写 `rk3576-eis-cam.dts`，先只保证电源、DDR、eMMC、UART0。
3. 用 `ddrbin_tool.py` 生成本板 DDR bin，并改 `RK3576MINIALL.ini` 的引用。
4. 核对内核 DMC/OPP 频点，和 DDR bin 的 1560 / 528 / 1068 / 1320 MHz 一致。
5. 确认 U-Boot 和 kernel 控制台都是 UART0 M0、1500000。
6. 确认启动顺序按板级规划：eMMC 优先，空白片或故障时走 SDMMC0 / USB Maskrom。

鲁班猫默认配置里的 `RK_KERNEL_DTS_NAME="rk3576-lubancat-generic"` 不能留作本板最终值。

## 8. 编译主机

这套 SDK 的根文件系统和镜像打包要在 Linux 上做。`ubuntu22.04\readme.md` 要求构建主机 Ubuntu 20.04 及以上，并安装：

```bash
sudo apt-get install binfmt-support qemu-user-static
sudo dpkg -i ubuntu-build-service/packages/*
sudo apt-get install -f
```

当前这台 Windows 机器可以完成文件提取、改 DTS、改配置、用 RKDevTool 烧录。真正编译 U-Boot、kernel、Ubuntu rootfs，需要 Ubuntu 编译主机或可用的 Linux 环境。

## 9. 建议构建顺序

在 Linux 编译主机进入工程根目录后：

```bash
./build.sh chip
# 选择 rk3576

./build.sh eis_cam_rk3576_ubuntu_lite_defconfig

./build.sh uboot
./build.sh kernel
./build.sh rootfs
./build.sh firmware
./build.sh updateimg
```

如果 `./build.sh chip` 仍列出其他 SoC，选 `rk3576`。如果本工程已经只保留 rk3576 芯片目录，按脚本实际菜单选择。

Ubuntu lite 根文件系统也可单独做：

```bash
cd ubuntu22.04
./mk-base-ubuntu.sh
# 选择 lite
./mk-ubuntu-rootfs.sh
# 选择 rk3576 和 lite
```

具体入口以移植后的 `build.sh` 菜单为准。先保证 `uboot`、`kernel`、`rootfs`、`updateimg` 四步能单独跑通。

## 10. 烧录和验收

硬件条件：

- 板子由电池或供电 Type-C 供电
- 烧录 Type-C 接电脑，走 USB2 OTG0
- 调试口接 UART0，1500000 8N1
- 需要进 Maskrom 时，复位采样期间拉低 `SARADC_IN0_BOOT`

验收标准：

1. Windows RKDevTool 能识别 Maskrom 或 Loader
2. `update.img` 或分区分文件能写入 eMMC
3. 拔掉烧录口和 SD 卡后，eMMC 能独立冷启动
4. 串口依次出现 DDR、U-Boot、kernel 日志
5. Ubuntu 22.04 lite 挂载 rootfs，串口能登录
6. 登录后 `uname -a` 显示 6.1 内核，根文件系统是 Ubuntu 22.04

这一步通过后，再在同一工程里加：

- IMX415 + RKISP
- ST7701 显示 + CST 触摸
- LVGL 相机页
- AIC8800D40
- BMI088

## 11. 移植检查清单

- [ ] `F:\eis camera\fw eis cam` 中有 `rkbin`、`u-boot`、`kernel-6.1`、`ubuntu22.04`
- [ ] 没有 `kernel-5.10`、`debian11`、`debian12`、`ubuntu20.04`
- [ ] 有 aarch64 工具链，没有 32 位 ARM 工具链
- [ ] 有 `lubancat-bin\initrd\arm64\initrd-6.1`
- [ ] 有 Windows RKDevTool 和 `rk3576-config.cfg`
- [ ] 已新建本板 `eis_cam_rk3576_ubuntu_lite_defconfig`
- [ ] 已新建本板 `rk3576-eis-cam.dts`
- [ ] DDR bin 和 ini 已按本板频点修改
- [ ] 顶层 `build.sh` 能选到 rk3576 和本板配置
- [ ] Linux 主机能编出 loader、boot、rootfs、updateimg
- [ ] 实板能从 eMMC 冷启动并登录 Ubuntu lite
