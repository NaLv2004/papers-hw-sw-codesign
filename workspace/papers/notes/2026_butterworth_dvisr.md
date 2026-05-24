# Deep Variational Inference Symbolic Regression (DVISR)

## 基本信息
Authors: James Butterworth, Gevik Grigorian, Alejandro DiazDelaO (University College London)
Venue / Source: arXiv:2605.01067
Date: 2026-05-01
Link: https://arxiv.org/abs/2605.01067
Code: 未提供
Local PDF: workspace/papers/pdf/2026_arXiv_Butterworth_DVISR.pdf (待下载)

## 一句话总结
DVISR 是 Deep Symbolic Regression (DSR) 的变分贝叶斯扩展，用 ELBO 的 integrand 替换原 DSR reward，并让 RNN 输出常数的分布参数（均值/方差），从而在表达式树上近似后验分布（变分推断）。

## 论文解决的问题
1. DSR（Deep Symbolic Regression）设计为找到单一最佳拟合表达式，而非推断后验分布
2. 贝叶斯符号回归需要可靠的 uncertainty quantification（不确定性量化），在安全关键应用中尤其重要
3. MCMC-based 贝叶斯符号回归难以扩展到高维空间，速度慢
4. 现有变分推断符号回归方法要么限制表达式为多项式（Fronk et al. 2024），要么计算上不可行（Sommerfelt & Hubin 2024）
5. 缺乏对表达式树和常数同时进行贝叶斯推断的方法

## 方法核心
1. **表达式生成架构**：使用 RNN 输出 token library 上的分类分布（类似 DSR），但增加：
   - 额外输出常数的正态分布参数（均值 mu 和方差 sigma）
   - 提供 previous token 作为 RNN 输入（DSR 只提供 parent 和 sibling）

2. **Reward 函数替换**（核心创新）：
   - DSR reward = squashed NRMSE
   - DVISR reward = log likelihood + log prior - log q_phi(f) （即 ELBO 求和被积分内的每一项）
   - R(f) = log L_theta(f|X,y) + log p(f) - log q_phi(f)
   - 目标：Max ELBO = E_q[log L + log p - log q] 等价于 Minimize KL(q_phi || p(f|X,y))

3. **训练方法**：REINFORCE policy gradient（不使用 DSR 的 risk-seeking policy gradient，因为会破坏 ELBO 目标）
   - Constant prior: p(f) = 1/N_expr * prod_i N(c_i; mu_c, sigma_c^2)
   - Likelihood: L_theta(f|X,y) = prod_i N(y_i; f(X_i), sigma_L^2)

4. **变分推断有效性验证**：
   - 在超小表达式空间（4个可能表达式）上直接计算真后验，验证 DVISR 收敛到正确后验（精度 8 位小数）
   - 有/无常数 token 两种设置都验证了后验恢复

## 它发现/生成/证明/综合了什么
1. **无常数实验**（token set: {+, *, sin, x0}, max tokens=3, 4 个可能表达式）：
   - y = x0^2, y = x0, y = 0.5 三种数据生成设置下，DVISR 后验与真后验一致到 8 位小数
   - ELBO 收敛到 log evidence，KL 散度趋近于零
   
2. **缩放实验**（max tokens 从 1 到 12）：
   - KL 散度随 max expression size 增加而增长（从 ~1e-14 到 ~1e-3 量级）
   - 表达式空间 > 12 个 token 时计算真后验不可行（组合爆炸）

3. **有常数实验**（token set: {+, *, cos, c, x0}, max tokens=3）：
   - 后验在表达式树（z）上 marginalize out constants 后与真后验一致到 8 位小数
   - 常数 token 使搜索空间变为无限（实际连续值），但 VI 仍能有效逼近

## Neural-symbolic / theorem proving / program synthesis 成分
- **程序合成**：RNN 生成表达式树的过程类似于程序合成中的 grammar-guided 生成
- **贝叶斯 program synthesis**：通过变分推断对程序空间做 posterior inference
- **不确定性量化**：提供每个表达式的概率而非单一最优解，这更接近 neural-symbolic 系统中的推理范式
- **不是 theorem proving**：不涉及形式化验证或推理步骤

## 硬件 / EDA / CIM / PIM 成分
- 本文不涉及硬件
- 但贝叶斯表达式推断可用于：硬件建模中从测量数据发现功耗/延迟/面积的解析表达式

## 与现有工作区论文的关系
前置工作：
- Deep Symbolic Regression (DSR, Petersen et al. 2021)：DVISR 的直接基础
- Bayesian Symbolic Regression (Jin et al. 2020)：MCMC-based 贝叶斯 SR
- Landajuela et al. 2022: DSR 的统一框架

相似工作：
- D-CIPHER (Kacprzyk et al. 2023)：PDE 发现的符号回归
- AI Feynman (Udrescu & Tegmark 2020)：基于模块分解的 SR
- LGF (Latent Grammar Flow)：同样是 ODE 发现，但使用 latent grammar embedding 而非 VI

可能形成对比的工作：
- EGG-SR：基于 DRL 的 SR + e-graph 等价性加速，不涉及后验
- CliffSearch：科学算法发现的进化方法，不涉及贝叶斯推断
- AutoSINDy：hybrid SR+SINDy 方法，不涉及后验

可作为 baseline 的工作：
- DSR baseline（比较 DVISR 与 DSR 的表现差异）

## 对用户研究方向的启发
1. **不确定性在算法发现中的角色**：DVISR 的贝叶斯方法提醒我们，通信算法发现也需要考虑不确定性——同一 BER 可能有多个等价的检测/译码算法结构
2. **变分推断作为搜索加速器**：在算法空间上维护一个变分后验代替穷举搜索，是通信算法发现的潜在范式
3. **常数作为可学习分布**：通信算法中的系数（滤波器系数、缩放因子、门限）可以用类似分布表示，而非确定性优化
4. **Prior 的重要性**：通信算法中可以有很强的 domain prior（如线性约束、功率约束），通过 prior 引导搜索

## 可迁移到通信或基带算法的方式
1. **贝叶斯信道估计器发现**：用 DVISR 类方法从信道测量数据中发现信道估计的解析表达式，附带不确定性
2. **检测算法的概率分布**：在 MIMO 检测算法空间上做变分推断，输出最有可能是最优检测器的分布
3. **滤波器系数不确定性量化**：对均衡器系数的贝叶斯解释，量化其在不同信道条件下的不确定性
4. **与 EGG-SR 结合**：在 DVISR 的 RNN 中加入等价性感知（通过 e-graph 聚合等价表达式的概率）

## 局限
1. **缩放性严重受限**：实验中仅处理 max token <= 12 的表达式，实际算法复杂度远超此范围
2. **无真实世界数据集**：所有实验都是 toy example（4 个可能表达式空间），没有在高维真实科学问题上验证
3. **未提供与现有方法在标准 benchmark 上的公平比较**：没有在 SRbench 等标准基准上比较
4. **Risk-seeking policy gradient 不可用**：因为会破坏 ELBO 目标，因此只能使用高方差的标准 REINFORCE
5. **RNN 架构过时**：作者承认可以用 transformer 改进，但未实施
6. **常数先验中 mu_c 和 sigma_c 是超参数**：需要人工设定

## 可能复现实验
1. 在简单 4 表达式空间上复现 DVISR 的后验收敛（验证 KL 趋近零）
2. 比较 DVISR vs. DSR 在简单回归任务上的结果（NMSE/posterior quality）
3. 实验常数 token 的后验分布是否合理

## 可能研究想法
1. **贝叶斯框架 + CliffSearch**：对 CliffSearch 中的每个节点附加后验分布做贝叶斯模型选择
2. **通信算法的不确定性感知搜索**：在算法发现中不仅搜索最佳检测器，还维护一个后验分布，最佳时选择最大后验，资源受限时选择更简单但是后验概率高的检测器
3. **使用更现代架构（transformer）改进 DVISR 的缩放性**，使其能处理更长达代码序列

## 推荐后续动作
略读（方法有趣但缩放性不足，且未与主流 SR 方法做有意义的比较，当前阶段对通信算法发现参考价值有限）
