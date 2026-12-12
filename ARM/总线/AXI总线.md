---
title: AXI总线
type: note
status: seed
tags:
  - AMBA
  - 总线协议
aliases:
  - AXI
  - AXI4
  - AMBA AXI
sources: []
updated_at: 2026-12-12
---
# AXI总线

AMBA 的高带宽档，CPU、DMA、加速器往内存走都用它。核心变化是把地址和数据彻底拆开：读、写各走独立通道，靠 `VALID`/`READY` 双向握手，所以能连续发地址、能乱序回数据。

## 五个通道

- 写：`AW`（地址）、`W`（数据）、`B`（写响应）
- 读：`AR`（地址）、`R`（数据）

每个通道独立握手，`VALID` 由发起方拉高、`READY` 由接收方拉高，两者同拍为高才算传输一拍——这是看波形时最容易看错的地方。

## burst 与约束

`AxLEN` 编码 1~256 拍，`AxSIZE` 定每拍字节数，`AxBURST` 支持 `FIXED`/`INCR`/`WRAP`。硬约束：**一个 burst 不能跨 4KB 边界**，因为从机用高位地址做译码，跨页就没法定位。写完后从机在 `B` 通道回 `BRESP`；读的最后一拍由 `RLAST` 标出。

## 顺序与并发

`AxID` 决定顺序语义：同 ID 必须保序，不同 ID 可以乱序完成，靠它支撑 outstanding（未回数据的请求堆积）。这也是 AXI 带宽高的原因——不需要等前一笔回来就能发下一笔。

## 几个容易混的变体

- AXI4 相对 AXI3：去掉 `WID`、burst 上限从 16 拍到 256 拍
- AXI4-Lite：无 burst、单拍、只做寄存器，接口简单
- AXI-Stream：没有地址通道，纯数据流，用于流式处理链路

## 待补

- `QoS` / `REGION` 信号的用途
- SoC 互联（NIC / CCI / NoC）里 AXI 端口的挂载与仲裁
- 4KB 边界限制在 DMA 驱动里的实际影响