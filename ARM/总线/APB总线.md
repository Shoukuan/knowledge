---
title: APB总线
type: note
status: seed
tags:
  - AMBA
  - 总线协议
aliases:
  - APB
  - AMBA APB
sources: []
updated_at: 2026-12-12
---
# APB总线

AMBA 里最轻的一档总线，只做寄存器和低速外设的读写：非流水、无 burst、一次一笔。SoC 里通常挂在 AXI/AHB 下面当二级总线，用分频后的 `PCLK` 跑。

## 传输模型

三个状态循环：`IDLE` → `SETUP`（地址相，`PSEL` 拉高）→ `ACCESS`（数据相，`PENABLE` 拉高）。`PREADY` 为低时 ACCESS 保持，所以零等待时一次读写固定占 2 拍，从机插入等待就拖长。

## 关键信号

- `PSELx` / `PENABLE`：片选与数据相标志，二者同时为高才算一次有效访问
- `PADDR` / `PWRITE` / `PWDATA` / `PRDATA`：地址、方向、写数据、读数据
- `PREADY`：从机就绪，唯一的反压手段
- `PSLVERR`：错误响应（APB3 起）
- `PSTRB` / `PPROT` / `PWAKEUP`：APB4 新增的字节选通、保护属性、唤醒

## 为什么值得单独记

调试时最常踩的两个坑：一是把 APB 当 AXI 用，以为能连续背靠背发地址——它每笔都要走完 SETUP+ACCESS 才能发下一笔；二是算外设访问延迟时忘了 `PCLK` 往往是核心时钟的 1/2 或 1/4，寄存器读写并不便宜。

## 待补

- 带等待周期的读写时序波形
- APB bridge（AXI/AHB-Lite → APB）的转换细节
- 典型外设地址映射实例