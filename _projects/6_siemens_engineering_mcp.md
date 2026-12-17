---
layout: page
title: Siemens Engineering MCP
description: A Windows Model Context Protocol server for inspecting and verifying selected TIA Portal engineering changes.
importance: 6
category: engineering tools
stack_line: C# · TIA Portal Openness · WinCC Unified · PLCSIM Advanced · MCP
show_on_zh: true
zh_category: 工程工具
zh_title: Siemens Engineering MCP
zh_blurb: 通过模型上下文协议（MCP）接入 TIA 博途、WinCC Unified 和 PLCSIM Advanced，支持项目检查，以及对指定工程修改进行预览、编译和回读。
---

I built a Model Context Protocol (MCP) server that connects a client to selected
projects and simulator instances on a Windows engineering workstation. The local
profile starts in inspection mode and enables engineering writes and simulator
writes independently.

## Engineering workflow

- **TIA Portal** reads Structured Control Language (SCL) blocks and previews
  changes to block bodies. For an authorised change, the workflow compiles and
  saves the project, then reopens it to read back the result.
- **WinCC Unified** previews and verifies a programmable logic controller (PLC)
  tag binding on an existing input/output field.
- **Simulation and runtime.** PLCSIM Advanced exposes symbolic values for reads
  and permits writes to explicitly allowed simulated inputs. The WinCC Unified Open Pipe
  interface returns configured runtime tags with values, quality and timestamps.
  Downloads remain operator-controlled.

## Verification

The repository records successful offline compilation and save-and-reopen
readback on TIA Portal V21 and V21.1 using disposable test projects. The V21
simulator and Unified Runtime checks cover matching PLC and operator interface values.
Full runtime acceptance remains open.

[View the source and verification notes on GitHub](https://github.com/zy13027/SiemensEngineeringMcp)
