# CPPL: A Circuit Prompt Programming Language

## 基本信息
Authors: Shuo Yin et al.
Venue / Source: arXiv
Date: 2026-05-18
Link: https://arxiv.org/abs/2605.17892
Code: https://github.com/SawyDust1228/CPPL
Local PDF: 未下载（当前 shell 网络受限）

## 一句话总结
它不是让 LLM 直接写 Verilog，而是先把生成空间压缩到可静态检查的 CPPL IR，这个方向明显优于纯 prompt 式 RTL 生成。

## 论文解决的问题
直接生成 Verilog 或原始 CIRCT IR 很难保证语法、宽度和层次一致性。

## 方法核心
Python DSL 声明接口和层次，JSON 风格 CPPL IR 暴露结构，编译器做宽度推断与合法性检查，再 lowering 到 CIRCT。

## 它发现 / 生成 / 证明 / 综合了什么
生成的是结构化电路 IR 和最终可综合 Verilog。

## Neural-symbolic / theorem proving / program synthesis 成分
本质上是约束化生成；验证主要来自静态合法性检查。

## 硬件 / EDA / CIM / PIM 成分
核心针对 CIRCT/Verilog 硬件流。

## 与现有工作区论文的关系
与 MLIR formal verification、PipeRTL 形成天然流水线：受限前端生成 -> IR 优化 -> 后端验证。

## 对用户研究方向的启发
如果通信硬件生成要可控，应该先设计 detector/decoder hardware IR，再让模型在其中生成，而不是开放文本生成。

## 可迁移到通信或基带算法的方式
定义 message passing / FFT / equalizer 的受限硬件 IR，自动生成再验证。

## 局限
验证强度仍有限；尚未体现功能级/时序级反例反馈闭环。

## 可能复现实验
用 CPPL 表达简单 FIR 或矩阵乘 datapath，比较 direct Verilog 与 IR-first 方式差异。

## 可能研究想法
CPPL-style baseband IR for provable hardware generation.

## 推荐后续动作
精读
