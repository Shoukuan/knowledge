---
title: Uboot启动
type: note
status: seed
tags:
  - 启动流程
aliases:
  - U-Boot 启动流程
  - uboot 启动
sources: []
updated_at: 2026-12-12
---
# Uboot启动

从板上电到交出内核控制权这一段。整体是三段接力：BootROM → SPL → U-Boot proper，每一段只干一件事，然后把自己换掉。

## 三段

- **BootROM**：芯片固化，从 eMMC/SD/SPI/UART 按顺序找可引导镜像，校验后载入 SRAM
- **SPL/TPL**：跑在 SRAM 里的小程序，初始化 DDR（含 DDR 训练）、时钟、串口，把 U-Boot proper 搬进 DDR
- **U-Boot proper**：完整功能版，跑在 DDR 里，管环境变量、网络、文件系统，最后启动内核

## proper 的主线

`_start`（汇编：设栈、关 MMU/cache、清 bss）→ `board_init_f`（DDR 可用前：串口、时钟、early malloc）→ `relocate_code`（把自身搬到 DDR 高端，`gd` 指针跟着改）→ `board_init_r`（DDR 可用后：外设、env、网络、存储）→ `main_loop`（倒计时，执行 `bootcmd`）。

调试启动问题时，`gd`（global_data）是指向 DDR 里运行副本的唯一线索，`relocate` 前后地址不一致是常见困惑点。

## 交给内核

`bootm` / `booti` 把 kernel、dtb、initrd 放到约定地址，通过 `bootargs`（或 DTB 的 `/chosen/bootargs`）传参，跳转时 MMU 与 D-cache 关闭、CPU 处于 SVC 模式。内核入口之后的流程见 [[Linux内核启动流程]] 与 [[start_kernel介绍]]。

## 待补

- SPL 阶段的 DDR 训练细节（与 [[DDR固件]] 呼应）
- Falcon mode：SPL 直接起内核，跳过 proper
- secure boot 的签名校验链
- 常见卡死点：串口无输出、DDR 初始化失败、`bootcmd` 环境变量损坏