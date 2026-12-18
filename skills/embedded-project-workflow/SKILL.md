---
name: embedded-project-workflow
description: 接手、设计、实现和调试嵌入式与 FPGA 工程。用于 STM32、FreeRTOS、TouchGFX、ESP-IDF、Vivado 和 Vitis 等涉及原生配置、代码接入、再生成或跨工具验证的任务。
---

# 嵌入式与 FPGA 工程协作

先确定用户要看到的结果。已定位的小改动直接处理相关文件和必要接口。按当前工程选择最相关的一份指南，遇到依赖再展开。按实际框架选择，裸机显示不自动引入 TouchGFX，普通“任务”也不意味着要用 RTOS。

## 按委托推进

- 只读分析时保留现场。用户要学习或自行配置时，指明实际软件位置、建议值、依据和可见结果。
- 委托实现、修复或交付工程时，自主完成范围内必要的原生配置、生成、代码接入和离线验证。根据已安装工具选择 CLI、Tcl、API 或 GUI，无需另等“代操作”指令。先保护未保存的编辑，避免旧窗口或旧脚本覆盖当前设计。
- 确需改变用户指定的接口、任务职责、资源或其他明确约定时，说明冲突、影响和可行选择，只询问无法从工程确定且影响结果的决定。继续推进独立工作。连接硬件、烧录、通电及驱动输出按实际授权执行，软件委托本身不授予这些权限。

## 工程判断

从当前配置、相关板级资料、实际调用链和最近有效结果出发。确认配置来源、谁可决定变化、何时生效。基础时钟、引脚和 DMA 映射修回原生配置，应用参数可在用户层维护。占位初始化须合法，最终值应在启动前生效，并经得起重启和后续初始化。用户逻辑放在正式扩展区或自有模块。

优先复用有效结构，尊重用户的自研、学习和移植目标。包内脚本只覆盖特定任务。遇到适配范围不符，可按当前工具的原生机制继续实施并独立验证。遇到来源冲突、保护条件或真实依赖缺失，先处理对应问题。

先打通可验证的功能链。保留可恢复基线，检查当前条件能否达到用户终点。即使局部指标好转，核心功能仍未前移时，也要重审方案。可以调整自行选择的架构、调度和临时假设，保留器件限制、用户限值和保护功能。

## 验证与交付

按改动验证实际行为。再生成后确认用户代码仍进入构建和调用链，留意空回调、弱默认任务和未连接端口。报告结果、对应版本和实际覆盖范围，区分配置、离线测试、目标构建、下载与板测。部分受阻时完成其余可行工作，说明具体缺口。

完整项目规划、全局架构重规划或明确要求规划图时，交付同一工程的引脚功能图和执行逻辑图。已有实施委托继续有效。首次只读概览和局部修改不自动增加制图。

## 按任务读取

| 当前任务 | 相关指南 |
|---|---|
| 完整项目规划（新建或既有工程整体规划）、全局架构重规划或明确要求规划图 | [引脚功能图与执行逻辑图](references/planning-diagrams.md) |
| 用户预配置、设计约定、跨工具分工、陌生工具 | [配置能力与约定](references/configuration-contracts.md) |
| 第一次读取、既有工程新增功能、人工结构变化 | [工程接手](references/existing-projects.md)；具体解释有缺口时再读相关工具章节 |
| 多阶段、中断恢复、多个副本或代理交接 | [长期任务](references/long-project-workflow.md) |
| CubeMX新建、基础配置、再生成或运行调参 | [CubeMX](references/stm32-cubemx.md) |
| RTOS职责、对象创建或分配发生变化，或需诊断其行为 | [FreeRTOS](references/freertos.md)；只读对象概览先用工程接手入口 |
| TouchGFX页面、交互、用户层或显示基础 | [TouchGFX](references/touchgfx.md)；基础配置另读CubeMX |
| ESP-IDF配置与组件 | [ESP-IDF](references/esp-idf.md)，现有证据限资料与源码 |
| FPGA模块选型、自写RTL或反复失败 | [IP选型](references/ip-selection.md) |
| 板型、原理图、参考工程、preset | [板级依据](references/board-evidence.md) |
| Vivado IP/XPM/BD、生成或版本问题 | [Vivado](references/vivado-workflow.md) |
| Zynq/MPSoC架构、PS/PL、地址与连接 | [Zynq/MPSoC](references/zynq-mpsoc.md) |
| XSA/SDT/平台/BSP、DMA与启动诊断 | [Vitis交接](references/vitis-handoff.md)，分层核实可执行阶段 |
| 首次闭环、短试转持续运行、时序/采样、故障与回归、验收目标变化 | [调试与证据](references/debug-retrospective.md) |
| 需要调用包内脚本 | [最小调用](references/execution-entries.md)，只读相关小节 |
| 确需补项目事实；核对外部材料 | [短事实模板](references/project-facts-template.md)；[来源](references/sources.md) |
