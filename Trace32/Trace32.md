---
title: Trace32
type: moc
status: active
tags: []
aliases:
  - Lauterbach
  - TRACE32
sources: []
updated_at: 2026-12-12
---
# Trace32

Lauterbach 调试器。目录里除了笔记，主要是官方手册（PDF）——不重写成摘要，按用途分组指路。

## 笔记

- [[调试工具-Trace32]] — 常用命令、Per 脚本、访问类别（Access Class）用法

## 手册

入门与培训：`app_t32start.pdf`（首次配置）→ `training_menu.pdf` → `training_debugger.pdf` → `training_jtag.pdf` → `training_practice.pdf`

命令与脚本：`general_ref_c/d/s/t` 四卷命令参考、`practice_ref.pdf`（PRACTICE 脚本语言）、`ide_ref.pdf`、`per_prog.pdf`（Per 脚本编程）

实践与排错：`practice_user.pdf`、`error.pdf`（错误码对照）

架构相关：`debugger_arm.pdf`、`debugger_riscv.pdf`、`app_arm_coresight.pdf`（配合 [[coresight]]）、`hypervisor_user.pdf`

RTOS 与多核：`rtos_freertos.pdf`、`rtos_nuttx.pdf`、`training_rtos_linux.pdf`、`training_debugger_smp.pdf`

其他：`backend_gtl.pdf`、`vdebug.pdf`、`virtual_targets.pdf`

## 图片

`单个Acess_Class描述*.png`、`常见访问组合.png`、`GROUP关键字.jpg`、`Per文件参考.jpg` — 访问类别与 Per 文件的速查图，正文里被引用。

## 缺口

- 没有真实的调试会话记录（连板、断点、multi-core 同步停机）
- Per 脚本只停留在语法，没有可复用的脚本样例