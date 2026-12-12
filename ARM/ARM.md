---
title: ARM
type: moc
status: done
tags: []
aliases: []
sources: []
updated_at: 2026-12-12
---
# ARM

CPU 核、异常模型、中断控制器、调试子系统。

## 架构

- [[异常和中断处理]] — ARM 异常模型，是读懂 GIC 和 Linux 中断的前提

## GIC

- [[GIC]]
- [[gic_600]] — GICv3 具体实现

## 调试

- [[coresight]]
- [[锁步核（lock-step）-软件冗余-可分核（split-step）]]

## 片上总线

- [[AHB总线]]
- [[APB总线]] — 寄存器与低速外设的轻量总线
- [[AXI总线]] — 高带宽主通道，五个独立通道

## 从哪开始读

1. [[异常和中断处理]] → [[GIC]] → [[gic_600]]，这条线读完再看 [[Linux]] 里的中断两篇

## 缺口

- 缺 GIC 到 Linux `irq_desc` 的对接说明
- 总线三篇都是协议本身，缺一次真实的 SoC 地址映射与仲裁分析