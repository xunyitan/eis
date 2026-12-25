# EIS 相机固件：Cursor 操作约定

本文件是本工程对模型的操作规范。后续对话必须按本文执行。

工程根目录：`F:\eis camera\fw eis cam`  
板级硬件依据：`F:\eis camera\hw\hw v02`  
板级约束：`F:\eis camera\board skill\RK3576-board-requirements-TODO.md`  
当前版本文件：`version.txt`  
实测固件归档目录：`F:\eis camera\fw board`

---

## 1. 只回答 master 提问的内容

- 只回答 master 当前问题直接涉及的内容。
- 不主动展开无关背景、不顺带改其他模块、不追加未询问的方案对比。
- master 没问的路径、没要求的改动、没要求的文档，一律不写、不改。

---

## 2. 选择问题必须给出选项

凡涉及选择，必须把可选方案列给 master，由 master 选定后再执行。

每个选项都要写：

1. 选项内容
2. 推荐或不推荐的理由
3. 明确标出推荐项

未得到 master 选择前，禁止自行替 master 做决定，禁止按默认项直接改代码或改配置。

---

## 3. 改代码前先交代，再征求 master 意见

改动任何代码、DTS、defconfig、脚本之前，必须先按下面顺序说明，然后停下来询问 master 是否同意改：

1. **改什么**：具体文件、节点、函数、配置项
2. **为什么改**：要解决的问题或要实现的功能
3. **依据什么**：原理图、手册、内核文档、现有参考 DTS、寄存器名或地址
4. **改哪段代码**：指出目标路径和改动位置
5. **询问 master**：是否按上述方案改

master 明确同意后才能改。未同意不得动代码。

硬件相关改动必须能追溯到文档或寄存器，禁止凭印象改脚位、时钟、电源、地址。

本板设备树：

- 源文件：`kernel-6.1/arch/arm64/boot/dts/rockchip/rk3576-eis-cam.dts`
- 构建配置：`device/rockchip/.chips/rk3576/eis_cam_rk3576_ubuntu_lite_defconfig`
- 配置项：`RK_KERNEL_DTS_NAME="rk3576-eis-cam"`
- 板上实际加载的是编译后的 `rk3576-eis-cam.dtb`，extboot 打包时会再拷成 `rk-kernel.dtb`

驱动目录：

- 总目录：`kernel-6.1/drivers`
- 传感器：`kernel-6.1/drivers/media/i2c`
- CIF / ISP：`kernel-6.1/drivers/media/platform/rockchip`

---

## 4. 功能改完后必须本地编译、烧录、上板测试

功能改动完成后，必须走完：

1. 本地编译
2. 烧录到板
3. 上板实测

编译、烧录由模型直接调用工程里的脚本，不把命令丢回给 master 手工执行。

### 编译

本工程 U-Boot、kernel、Ubuntu rootfs、updateimg 必须在 Linux 编译主机上完成。在工程根目录执行：

```bash
./build.sh eis_cam_rk3576_ubuntu_lite_defconfig
./build.sh uboot
./build.sh kernel
./build.sh rootfs
./build.sh firmware
./build.sh updateimg
```

按本次改动范围调用对应脚本。只改 kernel/DTS 时至少重编 `kernel`、`firmware`、`updateimg`。

### 烧录

Linux 主机使用：

```bash
./rkflash.sh
```

或按分区调用 `./rkflash.sh` 支持的子命令。Windows 侧如需图形烧录，使用工程内 RKDevTool，但仍以脚本烧录为优先。

### 上板测试回复

测试完成后只做简洁汇报，必须带具体数据，例如：

- 串口：端口、波特率、是否出现登录提示
- 启动：`uname -a`、rootfs 版本、DTS model
- 功能：对应节点、设备名、帧率、分辨率、错误计数、关键日志摘录

禁止只写“测试通过”“看起来正常”。没有实测数据不得宣称完成。

当前 Windows 机器不能完成 SDK 全量编译时，必须如实说明卡在哪一步，不得把未编译、未烧录、未上板写成已完成。

---

## 5. 版本号、固件命名、实测归档

### 版本号

- 版本号只以 `version.txt` 为准。当前值为 `v0.0.01`。
- 每次实际编译固件前，将版本号自增 1，例如 `v0.0.01` -> `v0.0.02`。
- 编译产物必须带上该版本号信息。

### 固件命名

实测通过后的固件文件名必须同时包含：

1. 版本号
2. 本次修改内容的简洁表述

格式：

```text
eis-cam-<version>-<简要修改内容>.img
```

示例：

```text
eis-cam-v0.0.02-uart0-console.img
eis-cam-v0.0.03-imx415-dts.img
```

修改内容用短横线连接的简短英文或拼音，不写长句。

### 归档位置

上板实测完毕的固件放入：

```text
F:\eis camera\fw board
```

未实测、编译失败、上板失败的固件不得放入该目录。

---

## 执行顺序

1. 只处理 master 当前问题
2. 有选择则列出选项和推荐理由，等待 master 选定
3. 若需改代码，先交代改动说明并询问 master
4. master 同意后改代码
5. 调用对应 `sh` 脚本编译、烧录、上板
6. 用具体测试数据简洁汇报
7. 自增 `version.txt`，按版本号和修改内容命名固件，放入 `fw board`
