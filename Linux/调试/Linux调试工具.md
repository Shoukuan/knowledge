---
title: Linux 调试工具
type: note
status: seed
tags:
  - Linux
  - 调试
  - gdb
  - ftrace
  - perf
aliases:
  - Linux debugging tools
  - 内核调试手段
sources: []
updated_at: 2026-12-11
---
# Linux 调试工具

围绕 Linux 用户态与内核态问题的排查手段索引。按「问题现象 → 先看哪里 → 需要什么前置条件」组织，避免只罗列工具名。

## 手段对照表

| 场景 | 首选手段 | 前置条件 |
| --- | --- | --- |
| 内核崩溃、Oops、panic | `dmesg` / 串口 log / `crash` 分析 kdump | 开启 kdump，保留 vmcore |
| 进程卡死、死锁 | `gdb` attach、`pstack`、`/proc/<pid>/stack` | 有调试符号，或内核栈可读 |
| 内核代码单步跟踪 | `kgdb` + `gdb` | 串口或网络连接，`CONFIG_KGDB` |
| 函数调用耗时、调用路径 | `ftrace`（function_graph）、`perf` | tracefs 挂载 |
| 性能热点、CPU 占用 | `perf record/report`、`perf top` | `perf_event_paranoid` 权限 |
| 内存泄漏、分配追踪 | `kmemleak`、`slabinfo`、`perf kmem` | `CONFIG_DEBUG_KMEMLEAK` |
| 动态插入探测点 | `kprobe` / `kretprobe` / `eBPF` | 内核版本、`CONFIG_KPROBES` |
| 系统调用与文件访问 | `strace`、`ltrace`、`bpftrace` | 无（用户态即可） |
| 时序问题、硬件相关 | Trace32 / Lauterbach、逻辑分析仪 | 调试口、芯片支持包 |

## 内核日志与崩溃分析

<!-- TODO: dmesg 时间戳与 loglevel、oops 关键字段（RIP/SP/Call Trace）怎么读 -->

## ftrace

<!-- TODO: available_tracers、set_ftrace_filter、function_graph 的用法与开销 -->

## perf

<!-- TODO: record/report 常用参数、火焰图生成流程、符号缺失的排查 -->

## gdb 与 kgdb

<!-- TODO: vmlinux 调试符号、attach 内核、断点与 watchpoint -->

## 待办

- [ ] 补一段「拿到一个 vmcore 之后的标准分析流程」
- [ ] 补 ftrace 与 perf 的开销实测数据
- [ ] 关联 [proc 文件系统](深入理解linux系统下proc文件系统内容.md) 中 `sysctl`、`/proc/sys` 的调试相关条目

## 参考

- 见 `sources` 字段与文末链接，逐步补充可信来源