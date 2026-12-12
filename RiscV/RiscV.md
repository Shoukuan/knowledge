---
title: RiscV
type: moc
status: done
tags: []
aliases:
  - RISC-V
sources: []
updated_at: 2026-12-12
---
# RiscV

RISC-V 指令集、启动与中断、验证环境。

## 架构

- [[基础指令集]]
- [[(RISCV) RISC-V System, Booting, And Interrupts]] — 启动与中断全景

## 中断

- [[plic_clint]] — PLIC 与 CLINT 的分工

## 验证

- [[riscv_dv]] — 指令集验证框架

## 从哪开始读

1. [[基础指令集]] → [[(RISCV) RISC-V System, Booting, And Interrupts]] → [[plic_clint]]

## 缺口

- 只有 4 篇，没有和 [[ARM]] 的对照笔记（异常等级 vs 特权级、GIC vs PLIC）