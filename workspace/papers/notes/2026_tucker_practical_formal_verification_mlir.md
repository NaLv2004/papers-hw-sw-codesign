# Practical Formal Verification for MLIR Programs

## 基本信息
Authors: Emily Tucker et al.
Venue / Source: arXiv
Date: 2026-05-01
Link: https://arxiv.org/abs/2605.01124
Code: 无公开链接
Local PDF: 未下载（当前 shell 网络受限）

## 一句话总结
这是今天最关键的一篇，因为它把“编译变换正确性”从口头承诺推进到了可操作的 MLIR 等价验证。

## 论文解决的问题
优化编译器和用户手写变换越来越多，但正确性通常缺乏系统验证。

## 方法核心
在受限程序类上，使用混合 concrete-symbolic interpretation 判断原程序与变换后程序语义等价，且复杂度对执行操作数近似线性。

## 它发现 / 生成 / 证明 / 综合了什么
它证明程序变换前后等价，而不是生成新程序本身。

## Neural-symbolic / theorem proving / program synthesis 成分
是形式化验证和等价检查，不依赖神经模型。

## 硬件 / EDA / CIM / PIM 成分
直接覆盖 MLIR-AIR、MLIR-AIE 和 mlir-opt，和硬件编译工具链强相关。

## 与现有工作区论文的关系
是 CPPL 和 PipeRTL 这类 IR 驱动硬件生成工作的验证基础设施。

## 对用户研究方向的启发
如果未来要让算法自动发现系统输出 MLIR/CIRCT/DSL kernel，就必须有这一层 verifier，否则闭环不可信。

## 可迁移到通信或基带算法的方式
- 验证 loop transform 不改变 detector 数学语义；
- 验证量化前后在形式化误差界内等价；
- 为 baseband DSL 到硬件 IR lowering 提供 correctness guardrail。

## 局限
当前程序子集有限；近似计算和浮点误差处理仍需扩展。

## 可能复现实验
挑一个简单矩阵乘/卷积/消息传递 kernel，沿 MLIR pass 链测试等价验证。

## 可能研究想法
verified baseband lowering with MLIR.

## 推荐后续动作
精读
