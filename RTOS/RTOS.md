---
title: RTOS
type: moc
status: done
tags: []
aliases: []
sources: []
updated_at: 2026-12-12
---
# RTOS

实时操作系统的横向对比与各家的实现细节。

## 对比

- [[Freertos和Threadx]] — 先读这篇再决定看哪个

## FreeRTOS

- [[Freertos使用]]
- [[内存管理]]

## ThreadX

- [[ThreadX文档]]

## NuttX

- [[NuttX简介]]

## 从哪开始读

1. [[Freertos和Threadx]] → 按选型结果进对应目录

## 缺口

- FreeRTOS 只有使用和内存两块，调度器与中断没写
- ThreadX、NuttX 各只有一篇，深度不够
- 缺一篇「RTOS 与 Linux 在中断/调度上的差异」