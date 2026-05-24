# Goedel-Prover-V2: Scaling Formal Theorem Proving with Scaffolded Data Synthesis and Self-Correction

## 基本信息
Authors: Yong Lin et al.
Venue / Source: ICLR 2026 / OpenReview
Date: 2026-05-10
Link: https://openreview.net/forum?id=j4C0nALrgK
Code: https://github.com/Goedel-LM/Goedel-Prover-V2
Local PDF: 未下载（当前 shell 网络受限）

## 一句话总结
把证明生成放进“生成 - 编译检查 - 自纠错”循环里，是 proof-guided synthesis 最有参考价值的开源基线之一。

## 论文解决的问题
如何在 Lean 形式化数学环境中稳定生成高质量证明，而不是只靠一次性采样。

## 方法核心
- scaffolded data synthesis 逐步扩难；
- Lean compiler feedback 驱动两轮自纠错；
- checkpoint averaging 提升稳健性。

## 它发现 / 生成 / 证明 / 综合了什么
它生成的是机器可检查证明对象，并通过编译器反馈修复错误证明轨迹。

## Neural-symbolic / theorem proving / program synthesis 成分
神经模型负责提出证明轨迹，Lean 编译器提供符号约束与错误反馈，构成强闭环。

## 硬件 / EDA / CIM / PIM 成分
无直接硬件成分。

## 与现有工作区论文的关系
前置工作：CLEVER、形式化代码生成基准。
相似工作：其它 Lean prover。
可能形成对比的工作：Program Synthesis via Test-Time Transduction。
可作为 baseline 的工作：未来 theorem-guided detector/decoder synthesis。

## 对用户研究方向的启发
如果把通信算法的更新规则、收敛条件、对称性和不变量写成 Lean/SMT 目标，类似的 verifier-guided self-correction 可能用于自动发现可证明的白盒迭代器。

## 可迁移到通信或基带算法的方式
- 给 detector/decoder 设计 proof obligation；
- 对候选更新规则做自动反例修正；
- 把 theorem proving 变成搜索裁剪器而不是事后证明器。

## 局限
还没有覆盖数值误差、定点量化、硬件时序等工程约束。

## 可能复现实验
先做最小版：针对简单 AMP/BP 更新式建立 Lean 规格，测试 verifier-guided rule search。

## 可能研究想法
证明驱动的消息传递规则发现器。

## 推荐后续动作
精读
