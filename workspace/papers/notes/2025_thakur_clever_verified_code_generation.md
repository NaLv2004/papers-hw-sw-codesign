# CLEVER: A Curated Benchmark for Formally Verified Code Generation

## 基本信息
Authors: Amitayush Thakur et al.
Venue / Source: NeurIPS 2025 Datasets and Benchmarks
Date: 2025-12-03
Link: https://nips.cc/virtual/2025/loc/san-diego/events/datasets-benchmarks-2025
Code: https://github.com/trishullab/clever-prover
Local PDF: 未下载（当前 shell 网络受限）

## 一句话总结
CLEVER 的价值不在模型结果，而在它给出了一个干净、难作弊、面向形式化验证的 benchmark 设计范式。

## 论文解决的问题
现有 verified code generation 评测经常存在测试泄漏、规格泄漏或可空转通过的问题。

## 方法核心
每题分成 specification generation 和 implementation generation，两者最终都由 Lean 做后验验证。

## 它发现 / 生成 / 证明 / 综合了什么
它不生成新算法，而是定义了可以逼迫模型真正做形式化推理的题集。

## Neural-symbolic / theorem proving / program synthesis 成分
以 Lean type checker 为最终裁判。

## 硬件 / EDA / CIM / PIM 成分
无直接硬件成分。

## 与现有工作区论文的关系
可作为 Goedel-Prover-V2、Program Synthesis via Test-Time Transduction 的评测对照面。

## 对用户研究方向的启发
通信领域若要做“可验证算法发现”，必须先有类似 CLEVER 的任务设计，避免只靠 BER 曲线或少量测试样例。

## 可迁移到通信或基带算法的方式
构建 detector/decoder/FFT kernel 的 formal spec + implementation benchmark。

## 局限
目前是 Lean/general coding benchmark，不含数值近似、定点误差与硬件成本。

## 可能复现实验
分析其 task schema，抽象出适合通信内核的 benchmark 模板。

## 可能研究想法
Baseband-CLEVER：面向信号处理 kernel 的 verified generation benchmark。

## 推荐后续动作
精读
