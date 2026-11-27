---
title: CR-GPIO上电默认上下拉与低有效接口处理（思澈全系）
type: mcu_check_rule
aliases: ["CR_GPIO_Default_PUPD","GPIO默认上下拉审图规则","低有效接口默认高电平审图规则"]
tags: ["企业MCU","AI审图规则","原理图审图","风险等级-一般"]
sources: [[SF32LB52X_UserManual_V0.8.8],[SF32LB52_Peripheral_GPIO],[SF32LB57_Peripheral_GPIO],[UM5701-SF32LB57x-用户手册_V0p1]]
mcu_family: ["SF32LB52","SF32LB57","通用-思澈全系"]
series_applicability: ["通用-全系列共用"]
mcu_model: ["思澈科技所有系列 MCU 芯片（SF32LB52 / SF32LB57 及后续系列）"]
hardware_version: ["全系列通用"]
risk_level: 一般
created: 2026-08-11
updated: 2026-11-27
---

## 摘要
校验思澈科技**所有系列 MCU** GPIO 上电/复位默认上下拉（PE 默认=1）处理；重点检出**低电平触发接口使用默认 PD GPIO 且未外部上拉 ≤5.1kΩ** 导致的上电误触发，适用于 SF32LB52 / SF32LB57 及后续系列。

## 核心硬件内容（背景）
上电后 IO 默认存在上拉或下拉（PE=1），软件须配置为所需状态。部分引脚默认态：PA03/PA11/PA12=PU、PA18=PU(SWDIO)、PA19=No Pull(SWCLK)，其余多为 PD。**所有内部有默认上下拉的 GPIO，在芯片上电或复位时都会恢复到默认状态**；运行期软件配置不能改变上电/复位瞬间的硬件默认电平。详见 [[SF32LB52_Peripheral_GPIO]]、[[SF32LB57_Peripheral_GPIO]] §默认上下拉、[[DR_GPIO_DefaultPUPD_HighZ]]。

## 专项业务内容 —— 原理图 AI 审图规则（必填）
1. **判定条件**：
   - ① PDF 原理图解析到某 GPIO 连接外部固定电平/外设使能/按键/总线时，核对上电默认 PU/PD 是否与外部电路期望一致。
   - ② 解析到 GPIO 连接**低电平触发通讯事件的接口**（低有效中断 / 使能 / 片选 / 请求 / 唤醒等，外部设备在上电期间要求该信号保持高电平）时，触发专项检查：
     - 默认 PU 的 GPIO → 通过（无需外部上拉）；
     - 默认 PD 的 GPIO → 检查是否有外部上拉电阻且**阻值 ≤5.1kΩ**；无外部上拉或阻值 >5.1kΩ → 命中。
   - 触发对象：GPIO 网络名、低有效信号命名（含 `/` 前缀、`_n`、`#` 等低有效标记）、外设中断/使能/片选脚。
2. **违规现象描述**：① 外部电路要求默认高却在内部默认下拉（或反之）导致上电瞬间误动作；② 低有效接口使用默认 PD GPIO 且未外部上拉或上拉电阻 >5.1kΩ，上电/复位瞬间被内部下拉为低，触发误通讯/误中断/误使能；③ 关键使能脚因默认上下拉在启动前被错误激活；④ 低功耗下未处理默认态导致悬空漏电/功耗升高。
3. **风险影响说明**：默认态冲突 → 上电误触发通讯事件/误中断/外设误使能/漏电流升高（一般；若误触发会进入产线/安全相关动作，按影响升级）。
4. **标准化整改方案**：
   - 低有效接口优先**换用默认 PU 的 GPIO 管脚**；
   - 若受 PINMUX/布线限制必须用默认 PD 的 GPIO，**增加外部上拉电阻，阻值 ≤5.1kΩ**；
   - 其余场景核对 Table 5-1 / Table 5-2 默认态；对敏感脚外部加确定电平或软件尽早配置；低功耗不用的输入脚配置确定电平或上下拉。
5. **知识库溯源依据**：[[DR_GPIO_DefaultPUPD_HighZ]]（含 2026-11-27 全系列补充约定）；[[SF32LB52X_UserManual_V0.8.8]] P66–P68（表 5-1 默认 PU/PD）；[[UM5701-SF32LB57x-用户手册_V0p1]] §5；[[SF32LB52_Peripheral_GPIO]]、[[SF32LB57_Peripheral_GPIO]]。

## 关联页面
- GPIO：[[SF32LB52_Peripheral_GPIO]]、[[SF32LB57_Peripheral_GPIO]]｜设计规范：[[DR_GPIO_DefaultPUPD_HighZ]]、[[DR_LowPower_IO_Retention]]｜芯片实体：[[SF32LB52x_batt|SF32LB52x]]、[[SF32LB52X]]、[[SF32LB57X]]、[[SF32LB57x_batt|SF32LB57x]]

## 原始来源完整引用
1. [UM5201‐SF32LB52x‐CN.pdf]，Raw：raw/mcu/all_chip/datasheets/UM5201‐SF32LB52x‐CN.pdf，P66–P68（表 5-1）
2. [UM5701-SF32LB57x-CN V0.1]，Raw：raw/mcu/all_chip/datasheets/UM5701-SF32LB57x-用户手册 V0p1.pdf，§5 GPIO
3. [用户补充设计约定]，2026-11-27，全系列通用（低有效接口上电/复位默认态与外部上拉 ≤5.1kΩ）

## 待核实问题
- 完整脚位默认态以对应型号手册表 5-1 / Table 5-2 为准；本规则「全系列通用」指适用范围，具体默认 PU/PD 须逐脚、逐型号核对。
