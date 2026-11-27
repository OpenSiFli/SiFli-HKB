---
title: DR-GPIO默认上下拉与高阻处理规范（思澈全系）
type: mcu_design_rule
aliases: ["DR_GPIO_DefaultPUPD_HighZ","GPIO上下拉高阻设计规范","GPIO默认态低有效接口上拉规范"]
tags: ["企业MCU","通用设计规范","GPIO/信号","原理图审图/故障分析/报告输出"]
sources: [[SF32LB52X_UserManual_V0.8.8],[SF32LB52_Peripheral_GPIO],[SF32LB57_Peripheral_GPIO],[UM5701-SF32LB57x-用户手册_V0p1]]
mcu_family: ["SF32LB52","SF32LB57","通用-思澈全系"]
series_applicability: ["通用-全系列共用"]
mcu_model: ["思澈科技所有系列 MCU 芯片（SF32LB52 / SF32LB57 及后续系列）"]
hardware_version: ["全系列通用"]
created: 2026-08-11
updated: 2026-11-27
---

## 摘要
思澈科技**所有系列 MCU** GPIO 上电/复位默认上下拉（PE 默认=1）与高阻处理规范；重点约束**低电平触发接口的默认高电平保持**，防止上电/复位瞬间误触发。适用于 SF32LB52 / SF32LB57 及后续所有系列。

## 核心硬件内容
### 1. 规范主题与适用范围
- 主题：GPIO 默认态、上下拉电阻、高阻态、开漏输出、中断使能；**低有效接口的上电/复位默认电平保持**。
- 适用：**思澈科技所有系列 MCU 芯片**（含 SF32LB52 家族、SF32LB57 家族及后续系列），3.3V 供电与电池供电两系列均适用。
- 52 家族引脚范围：3.3V 系列 SF32LB52X 全部 45 个 GPIO（PA00–PA44，含 PA21）与电池系列 SF32LB52x 共 44 个 GPIO（**无 PA21**，pin24 为电源引脚 VCC）。
- 57 家族引脚范围：PA00–PA57（QFN68=47 / QFN80·BGA112=58，供电系列不决定 GPIO 引出数量）。

### 2. 设计要求
- **上电/复位恢复默认态（全系列通用）**：所有内部有默认上下拉的 GPIO，在芯片上电或复位时都会恢复到默认状态（PU / PD / No Pull，以对应型号管脚表为准）；软件运行后的配置不能替代上电/复位期间的硬件默认态。
- 上电后 IO 默认存在上拉或下拉（PE=1），软件须配置为所需状态。典型默认态：PA03/PA11/PA12=PU、PA18=PU(SWDIO)、PA19=No Pull(SWCLK)，其余多为 PD（以手册表 5-1 为准）。
- **低有效接口必须保持高电平时的选脚规则（全系列通用）**：若外部连接的接口在**低电平时触发通讯事件**（如低有效中断、使能、片选、唤醒/请求信号等），且该信号在上电/复位期间**必须保持高电平**，则：
  1. **优先选用默认 PU 的 GPIO 管脚**；
  2. 若只能选用**默认 PD** 的 GPIO 管脚，则**必须在外部增加一个上拉电阻，且上拉电阻阻值不大于 5.1kΩ（≤5.1kΩ）**，以抵消内部下拉、保证上电/复位期间为高电平。
- 选脚时须核对对应型号的复位默认态表（52：UM5201 §5 表 5-1；57：UM5701 §5 / 规格书 Table 5-2），**不得仅按运行期软件配置推断**。
- 高阻配置：PE=0 + IO 设为 GPIO 功能 + GPIO 输出使能关闭。
- 开漏输出：使能内部上拉(PE=1,PS=1) 或外部上拉；开漏0=OE=1,O=0；开漏1=OE=0。
- 中断：不用时须关闭中断使能，避免误触发；中断条件由 IPH/IPL/ITR 配置。

### 3. 约束禁忌
- **禁止**在低有效接口上直接使用默认 PD 的 GPIO 而不加外部上拉；**禁止**将外部上拉电阻取大于 5.1kΩ（否则无法保证上电/复位期间保持高电平）。
- 使能输入功能的数字 IO 若悬空，低功耗电流升高 → 必须配置确定电平（接确定输出或上下拉）。
- 多个外设接口信号指定到同一 IO 会引起功能错误（PINMUX 配置须唯一）。
- 低功耗不用的输入脚须配置确定电平或上下拉，避免悬空。

### 4. 规范依据
- [[SF32LB52X_UserManual_V0.8.8]] §5（P64–P68，表 5-1、HPSYS_GPIO 寄存器）；原厂 Datasheet Table 5-1/5-2。
- [[UM5701-SF32LB57x-用户手册_V0p1]] §5 GPIO；[[SF32LB57_Peripheral_GPIO]]（PE/PS 上下拉配置、复位默认态）。
- **用户补充设计约定（2026-11-27）**：「所有内部有默认上下拉的 GPIO，在芯片上电或复位时都会恢复到默认状态；低电平触发通讯事件且必须保持高电平时，选默认 PU GPIO，或默认 PD GPIO 外部上拉 ≤5.1kΩ；适用于思澈科技所有系列 MCU 芯片。」

## 关联页面
- GPIO 外设：[[SF32LB52_Peripheral_GPIO]]｜[[SF32LB57_Peripheral_GPIO]]｜芯片实体：[[SF32LB52x_batt|SF32LB52x]]、[[SF32LB52X]]、[[SF32LB57X]]、[[SF32LB57x_batt|SF32LB57x]]
- 校验规则：[[CR_GPIO_Default_PUPD]]、[[CR_FloatingIO_LowPower]]、[[CR_Reset_Levels]]
- 低功耗：[[DR_LowPower_IO_Retention]]

## 原始来源完整引用
1. [UM5201‐SF32LB52x‐CN.pdf]，Raw：raw/mcu/all_chip/datasheets/UM5201‐SF32LB52x‐CN.pdf，§5（P64–P68）
2. [DS5202-SF32LB52X-Datasheet V0p2p6.pdf]，Raw：raw/mcu/all_chip/datasheets/，Table 5-1/5-2
3. [UM5701-SF32LB57x-CN V0.1]，Raw：raw/mcu/all_chip/datasheets/UM5701-SF32LB57x-用户手册 V0p1.pdf，§5 GPIO
4. [用户补充设计约定]，2026-11-27，全系列通用（低有效接口上电/复位默认态与外部上拉 ≤5.1kΩ）

## 待核实问题
- 完整脚位默认态以对应型号手册表 5-1 / Table 5-2 为准，审图/固件须逐脚核对；本页「全系列通用」指规则适用范围，不表示各型号默认态表相同。
