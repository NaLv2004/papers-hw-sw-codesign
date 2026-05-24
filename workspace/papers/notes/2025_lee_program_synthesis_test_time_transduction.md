# Program Synthesis via Test-Time Transduction

## 基本信息
Authors: Kang-il Lee et al.
Venue / Source: arXiv / OpenReview forum
Date: 2025-09-22
Link: https://arxiv.org/abs/2509.17393
Code: https://github.com/klee972/SYNTRA
Local PDF: 未下载（当前 shell 网络受限）

## 一句话总结
把测试时输入变成主动查询信号，从而缩小程序假设空间，比纯离线泛化式综合更接近“面向部署条件”的算法搜索。

## 论文解决的问题
传统 program synthesis 在训练样本少、测试分布复杂时鲁棒性不足。

## 方法核心
在有限假设类上，把选定测试输入的输出预测当作筛选条件，用 greedy maximin 选择高价值查询。

## 它发现 / 生成 / 证明 / 综合了什么
生成满足规范的候选程序，并通过测试时信息持续排除不一致程序。

## Neural-symbolic / theorem proving / program synthesis 成分
核心是 program synthesis；约束来自离散假设一致性，而不是 theorem prover。

## 硬件 / EDA / CIM / PIM 成分
无。

## 与现有工作区论文的关系
与 CLEVER 互补：CLEVER 更像验证基准，它更像搜索策略。
可与 Goedel-Prover-V2 结合：把 verifier 查询替换为 proof/checker 查询。

## 对用户研究方向的启发
对通信算法发现而言，测试时输入可对应极端信道、稀疏图、量化边界、迭代不收敛样本，这比随机训练集更接近真正需要解决的难点。

## 可迁移到通信或基带算法的方式
- 对 BP/AMP 更新式做 edge-case guided 搜索；
- 用固定硬件输入模板筛选可综合 kernel；
- 结合定点误差仿真做 test-time hypothesis elimination。

## 局限
没有形式化正确性保证；强依赖假设类设计质量。

## 可能复现实验
将 MIMO detector 的迭代更新模板离散化，在极端信道样本集上做 transductive 规则筛选。

## 可能研究想法
test-time constrained message passing synthesis。

## 推荐后续动作
精读
