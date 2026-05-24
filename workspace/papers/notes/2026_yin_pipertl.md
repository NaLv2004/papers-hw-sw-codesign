# PipeRTL: Timing-Aware Pipeline Optimization at IR-Level for RTL Generation

## 基本信息
Authors: Shuo Yin et al.
Venue / Source: arXiv
Date: 2026-05-03
Link: https://arxiv.org/abs/2605.01836
Code: 无公开链接
Local PDF: 未下载（当前 shell 网络受限）

## 一句话总结
把 pipeline 调优前移到 CIRCT 级 IR，并用全局优化替代局部启发式，是“编译器知道更多结构”这一方向的强证据。

## 论文解决的问题
后端 retiming 在低层网表上做优化时已经丢失大量高层结构。

## 方法核心
显式建模寄存器迁移合法性，用 learned timing predictor 近似后端时延，再在 timing 约束下求解全局 min-cost flow。

## 它发现 / 生成 / 证明 / 综合了什么
它综合更优的流水线寄存器布局，而不是发现新算法。

## Neural-symbolic / theorem proving / program synthesis 成分
主要是约束优化，不是 theorem proving。

## 硬件 / EDA / CIM / PIM 成分
强，直接作用在 RTL generation / CIRCT 流上，并报告 delay/power/area。

## 与现有工作区论文的关系
是 CPPL 下游优化层，也需要 MLIR formal verification 做 correctness guardrail。

## 对用户研究方向的启发
未来若把算法搜索空间拉进硬件流，pipeline/latency 约束可直接成为搜索目标，而不只是后处理。

## 可迁移到通信或基带算法的方式
对高吞吐 detector、decoder、FFT datapath 进行 latency-aware IR 级结构搜索。

## 局限
仍以给定算法结构为前提，离“硬件反向生成算法”还有一步。

## 可能复现实验
在简单 streaming kernel 上复现 IR 级 pipeline relocation。

## 可能研究想法
latency-constrained message-passing unrolling on hardware IR.

## 推荐后续动作
精读
