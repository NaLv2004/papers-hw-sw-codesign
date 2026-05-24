# PRO-V: An Efficient Program Generation Multi-Agent System for Automatic RTL Verification

## 基本信息
Authors: Yujie Zhao et al.
Venue / Source: arXiv
Date: 2025-06-13
Link: https://arxiv.org/abs/2506.12200
Code: https://github.com/stable-lab/Pro-V
Local PDF: 未下载（当前 shell 网络受限）

## 一句话总结
PRO-V 值得保留，不是因为它用了 agent，而是因为它把静态分析和验证反馈显式送回生成环。

## 论文解决的问题
自动生成 RTL testbench 时，模型容易产生 HDL 逻辑错误，验证成本高。

## 方法核心
best-of-n 采样 + 自动 prompt 生成 + LLM-as-a-judge，把编译器规则分析翻译成可消费反馈。

## 它发现 / 生成 / 证明 / 综合了什么
生成 testbench 与验证工作流，用反馈提升验证成功率。

## Neural-symbolic / theorem proving / program synthesis 成分
更接近工具增强程序生成，而非完整形式化推导。

## 硬件 / EDA / CIM / PIM 成分
直接针对 RTL verification。

## 与现有工作区论文的关系
可作为 CPPL 这类前端生成方案的验证后端，也可与 MLIR formal verification 一起构成多层检查。

## 对用户研究方向的启发
如果未来做基带硬件自动生成，testbench/反例生成器应该从第一天就进入闭环，而不是最后补。

## 可迁移到通信或基带算法的方式
为 LDPC/MIMO/FFT RTL 自动生成 testbench 和 corner-case verification。

## 局限
更多是仿真和规则反馈，不是严格 formal proof。

## 可能复现实验
拿一个现成 baseband RTL 模块，评估自动 testbench 的 corner-case 覆盖率。

## 可能研究想法
counterexample-driven baseband RTL verification agent.

## 推荐后续动作
略读
