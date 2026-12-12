---
title: Linux
type: moc
status: done
tags: []
aliases: []
sources: []
updated_at: 2026-12-12
---
# Linux

嵌入式 Linux 主线：启动、内存、调度、中断、驱动、调试。

## 总览

- [[Linux内核]] — 内核整体结构
- [[Linux嵌入式系统开发]] — 板级与系统视角
- [[Linux工具]]

## 启动流程

uboot 是前置，内核启动是主线，时间优化偏工程。

- [[Uboot启动]] — 从 BootROM 到交出内核的三段接力
- [[【ARM】Uboot代码分析-阿里云开发者社区]]
- [[超详细分析Bootloader（Uboot）到内核的启动流程（万字长文！）]]
- [[Linux内核启动流程]]
- [[start_kernel介绍]]
- [[start_kernel详解系列之【setup_arch】]]
- [[Linux 启动时间优化实战，2.41 秒启动应用]]

## 内存管理

- [[内存管理总结]] — 先读这篇拿地图
- [[Linux内存管理初始化]]
- [[Kmalloc和Vmalloc的区别]]
- [[NUMA架构]]
- [[bin的技术小屋--聊聊Linux内核]]

## 进程调度

- [[linux进程调度]]
- [[Linux CFS 调度器原理设计与内核实现]]

## 中断

- [[linux3.10 中断处理过程（一）中断初始化及irq处理详解（汇编部分）]]
- [[Linux内核中的软中断、tasklet和工作队列详解]]

## 驱动

- [[linux平台设备驱动架构详解 Linux Platform Device and Driver]] — 设备模型主线
- [[【原创】linux设备模型之kset_kobj_ktype分析]]
- [[Linux字符设备]]
- [[Linux驱动常用API整理]]
- I2C：[[i2c驱动]]
- ALSA：[[ALSA 音频系统：物理链路篇]]
- V4L2：[[v4l2的学习建议和流程解析]]
- DMA-BUF：[[Linux/驱动/DMA-BUF/概念|概念]]

## 调试

- [[Linux调试工具]]
- [[Vmware+gdb调试Linux内核]]
- [[深入理解linux系统下proc文件系统内容]]

## 从哪开始读

1. 要全景：[[Linux内核]] → [[内存管理总结]] → [[linux平台设备驱动架构详解 Linux Platform Device and Driver]]
2. 要搞懂开机：两篇 uboot → [[Linux内核启动流程]] → [[start_kernel介绍]] → [[start_kernel详解系列之【setup_arch】]]
3. 要调驱动：[[Linux字符设备]] → [[Linux驱动常用API整理]] → 对应子系统（I2C / ALSA / V4L2）

## 缺口

- 中断线只有汇编分析和软中断两篇，中间缺 GIC → Linux 的接线过程（见 [[ARM]]）