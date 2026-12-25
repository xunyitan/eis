# RK3576 最小系统移植状态笔记（2026-12-25）

依据 RK3576-ubuntu-min-transplant.md 执行。源 `F:\eis camera\fw linux`，目标 `F:\eis camera\fw eis cam`。

## 已完成

1. **提取拷贝全部成功（robocopy /E /XD .git，0 失败）**：
   rkbin(62.9MB/558 文件)、u-boot(87.3MB/13927)、device\rockchip\common(379MB/964)、device\rockchip\.chips\rk3576(22 文件)、aarch64 工具链 gcc-arm-10.3(689MB/5931)、lubancat-bin(83.4MB/10)、ubuntu22.04(368MB/669)、tools(212MB/246)、kernel-6.1(1.537GB/88683)；顶层 build.sh/Makefile/rkflash.sh 已拷。
2. **完整性核对通过**：
   - 禁拷项确认不存在：kernel-5.10、debian11、debian12、ubuntu20.04、prebuilts\gcc\linux-x86\arm、.manifests、.repo
   - aux.c 存在：kernel-6.1\drivers\gpu\drm\nouveau\nvkm\subdev\i2c\aux.c（5226 字节）
   - RK3576 rkbin 齐全：1560MHz DDR bin、spl_v1.07、usbplug_v1.04、boost_v1.02、bl31_v1.14.elf、bl32、RK3576MINIALL.ini、RK3576TRUST.ini、ddrbin_tool.py
   - RKDevTool.exe、rk3576-config.cfg、DriverAssitant、upgrade_tool zip、Linux_Upgrade_Tool、rk3576-package-file/mkupdate.sh 齐全
   - .chips/rk3576 里 parameter-extboot.txt、package-file-extboot、boot.its、zboot.its、LubanCat_rk3576_ubuntu_lite_defconfig 齐全
   - 内核 defconfig 齐全：lubancat_linux_rk3576_defconfig、rk3576.config；u-boot/configs/rk3576_defconfig 存在

## 待办（进行中）

**2026-12-25 14:45 更新：#1–#8 已全部完成，明细如下**

1. ~~修 initrd-6.1 占位~~ ✅ 已用 initrd-6.1.84（8436090 字节）复制覆盖 lubancat-bin\initrd\arm64\initrd-6.1。
2. ~~新建 eis_cam_rk3576_ubuntu_lite_defconfig~~ ✅ 已建，逐字按移植文档 4.6 代码块（含 RK_KERNEL_DTS_NAME="rk3576-eis-cam"、RK_PACKAGE_NAME="eis-cam-${RK_CHIP}-ubuntu22.04-lite"）。
3. ~~写 rk3576-eis-cam.dts~~ ✅ 已建：include rk3576/rk3576-linux/rk3576-rk806 dtsi；vcc5v_dcin/vcc_sys 固定调节器；&uart0 okay + chosen stdout-path "serial0:1500000n8"（aliases serial0=&uart0 在 rk3576.dtsi:59）；&i2c1 okay（rk806@23 在 rk3576-rk806.dtsi，INT GPIO0_A6 低有效）；&sdhci 8bit HS400ES；&saradc okay vref=<&vcca_1v8_s0>；adc-keys saradc ch1 code 250（SDK 头文件无 KEY_RECOVERY 宏，数字 250 参考 rk3576-lubancat-3-ddr-emmc-test.dts:167，标 TODO）；cpu_l0/cpu_b0/gpu/rknpu 电源映射。
4. ~~DMC 频点~~ ✅ ddrbin_tool.py 回读 v1.09 1560MHz bin：**LP4X 实际档 lp4x_freq=1560、f1=528、f2=1068、f3=1560、f4/f5=0，boot_fsp=0；1320 只存在于 LP5 段（534/1320/1968），本板 LP4X 无此档**。DTS 里仅 disabled opp-2736000000，未凭空加 1320 档，并留 TODO：若确需 1320 档须在 Linux 上用瑞芯微 DDR 工具重生成 bin。
5. ~~改 RK3576MINIALL.ini~~ ✅ 两处（CODE471 Path1 行 8、FlashData 行 19）均改为 rk3576_ddr_lp4_1560MHz_lp5_2736MHz_v1.09.bin，已复核无 1848 残留。
6. ~~ddrbin 频点回读~~ ✅ 见第 4 条。
7. ~~dts Makefile~~ ✅ 第 34 行新增 dtb-$(CONFIG_CPU_RK3576) += rk3576-eis-cam.dtb。
8. ~~串口核对~~ ✅ u-boot configs/rk3576_defconfig：CONFIG_DEBUG_UART_BASE=0x2ad40000、CONFIG_BAUDRATE=1500000；内核 rk3576.dtsi uart0=serial@2ad40000 默认 uart0m0_xfer；rk3576-linux.dtsi chosen bootargs earlycon uart8250 0x2ad40000 console=ttyFIQ0 root=PARTUUID=614e0000-0000（与 parameter-extboot.txt 一致）。
9. .chips/rk3576\rockchip_defconfig 也是链接占位文本（指向 LubanCat_rk3576_debian_gnome_defconfig）。流程用 ./build.sh eis_cam_rk3576_ubuntu_lite_defconfig 显式加载，不受影响；留待 Linux 主机验证。

## 边界

- 编译（uboot/kernel/rootfs/updateimg）必须去 Linux 主机，本机 Windows 只做提取、改造、之后用 RKDevTool 烧录。
- 电源/IO 电压/eMMC 脚位以 F:\eis camera\hw\hw v02 原理图为准；板级依据 F:\eis camera\board skill\RK3576-board-requirements-TODO.md（PMUIO1 3.3V、UART0_M0 GPIO0_D4/D5、eMMC SDHCI 8bit VCC3.3/VCCQ1.8、I2C1 M0 接 RK806S、KEY2=SARADC_IN1、启动序 eMMC→SDMMC0→USB、SARADC_IN0_BOOT 拉低进 Maskrom、DDR 频点 1560/528/1068/1320 boot_fsp=0）。
- 板级文档提过 SDK v1.09 bin，板级规划底版是 v1.13；以本工程 v1.09 实际回读为准。
