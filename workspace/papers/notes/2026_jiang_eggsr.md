# EGG-SR: Embedding Symbolic Equivalence into Symbolic Regression via Equality Graph

## 基本信息
Authors: Nan Jiang (UTEP), Ziyi Wang, Yexiang Xue (Purdue University)
Venue / Source: ICLR 2026, arXiv:2511.05849
Date: 2026-02-12 (arXiv v2)
Link: https://arxiv.org/abs/2511.05849
Code: Project page at https://nan-jiang-group.github.io/egg-sr
Local PDF: workspace/papers/pdf/2026_ICLR_Jiang_EGGSR.pdf (待下载)

## 一句话总结
EGG-SR 通过 equality graph (e-graph) 将符号等价性嵌入到三种符号回归方法（MCTS、DRL、LLM）中，用 e-graph 紧凑表示一组等价表达式并避免冗余探索，理论上提供了更紧的 MCTS regret bound 和更低的 DRL 梯度方差。

## 论文解决的问题
1. 符号回归的搜索空间随数据维度指数增长（NP-hard），需要约简搜索空间的方法
2. 许多表达式虽然语法不同但定义相同的数学函数（如 log(x^2 y^3)、log(x^2)+log(y^3)、2log(x)+3log(y)），现有算法将它们当作不同输出来处理，导致冗余探索和学习缓慢
3. 如何统一地将符号等价性嵌入到现代符号回归学习框架（MCTS、DRL、LLM）中是一个开放问题
4. 显式维护等价表达式的集合在时间和内存上不可扩展

## 方法核心
1. **Equality Graph (E-graph)**：通过 e-class（等价类）和 e-node（操作节点）紧凑编码等价表达式集合，共享公共子表达式只存储一次
   - 用 context-free grammar 表示符号表达式
   - 用 rewrite rules 编码已知数学恒等式（如 log(ab) -> log(a)+log(b), sin^2(a)+cos^2(a) -> 1）
   - Equality saturation: 迭代应用 pattern matching 和 merging，直至没有规则可应用
   - Extraction: cost-based extraction 或 random-walk sampling 从饱和 e-graph 中提取表达式

2. **Egg-MCTS**：在 MCTS backpropagation 阶段，除了更新选中的路径，还使用 e-graph 识别等价路径并同时更新它们
   - 类似 transposition table 的思想，但基于符号等价性而非精确哈希
   - 有效减少了搜索树的 effective branching factor
   - 理论保证：achieving asymptotically tighter regret bound (kappa_inf <= kappa)

3. **Egg-DRL**：对每个采样序列构造 e-graph，采样 K-1 个等价序列，然后使用聚合概率的 policy gradient 估计器
   - g_egg(theta) = 1/N sum_i (reward(tau_i) - b') grad log sum_k p_theta(tau_i^(k))
   - 理论保证：无偏估计器，且严格降低梯度方差（Rao-Blackwellization 风格）

4. **Egg-LLM**：LLM 生成 Python 函数后，解析为符号表达式，通过 e-graph 生成语义等价表达式集合，在下轮 prompt 中作为丰富反馈呈现给 LLM

## 它发现/生成/证明/综合了什么
1. **理论结果**：
   - Theorem 3.1: Egg-MCTS 的 regret bound 为 O~(n^{-log(1-gamma)/log kappa_inf})，其中 kappa_inf <= kappa（标准 MCTS）
   - Theorem 3.2: Egg-DRL 的梯度估计器无偏且方差严格小于标准 DRL
   
2. **实验发现**：
   - Egg-MCTS 在三角函数数据集上一致优于标准 MCTS，中位数 NMSE 从 0.006-0.147 降至 <1e-6-0.009（noiseless）/ 0.005-0.121（noisy）
   - Egg-DRL 的估计目标方差显著降低，NMSE 从 0.030-2.990 降至 0.020-2.168
   - Egg-LLM 在四个科学 benchmark 上多数设置优于 LLM-SR baseline（IID 和 OOD 均有提升）
   - E-graph 的内存效率比数组方法指数级更优（n=80 变量时差距达 ~100x）
   - Egg 模块的计算开销在 DRL 流程中可忽略（远小于 coefficient fitting 和 gradient update）
   - 搜索树增长更快（Egg-MCTS 探索更多节点），同时保持更好的准确性

## Neural-symbolic / theorem proving / program synthesis 成分
- **核心是符号回归**：使用 grammar-based 表示 + e-graph 来做符号等价性推理
- **符号等价性**：rewrite rules 编码的数学恒等式类似于定理证明中的 rewrite system
- **E-graph 与传统 theorem proving 的关系**：equality saturation 概念起源于程序综合和形式验证社区
- **三种算法的鲁棒整合**：MCTS 搜索、DRL 策略优化、LLM prompt tuning 分别受益于同一 e-graph 基础设施
- **偏序关系**：本文的等效推理类似于重写逻辑（rewriting logic），但更局限（仅数学恒等式，不涉及复杂推理规则）

## 硬件 / EDA / CIM / PIM 成分
- 论文不涉及硬件
- 但 e-graph 在硬件综合中有应用（文中引用了硬件综合中的 cost-aware rewrites 如 Ustun et al. 2022）
- E-graph 技术是 MLIR/编译器优化中 equality saturation 方法的基础，潜在可应用于 MLIR pass 优化

## 与现有工作区论文的关系
前置工作：
- Deep Symbolic Regression (DSR, Petersen et al. 2021)：DRL baseline 的基础
- LLM-SR (Shojaee et al. 2025)：LLM 基线
- Symbolic Physics Learner (Sun et al. 2023)：MCTS-based SR baseline
- AI-Feynman / AI-Descartes：knowledge-guided 科学发现

相似工作：
- de Franca & Kronberger (2025)：将 e-graph 用于 GP-based SR 的冗余个体检测
- LGF (Latent Grammar Flow)：同样使用 grammar-based 表示，但嵌入 latent space 而非 e-graph

可能形成对比的工作：
- AutoSINDy：符号回归的另一种加速策略（SR + SINDy hybrid），不涉及 e-graph
- DVISR：贝叶斯扩展 DSR，用 VI 替代 DRL 中的 REINFORCE

可作为 baseline 的工作：
- EGG-SR 本身就是 baseline：三种模式（MCTS、DRL、LLM）可作为通信环境中的符号回归参考

## 对用户研究方向的启发
1. **符号等价性是算法发现中的核心概念**：通信算法中的数学等价性（如不同形式的 MMSE 检测器、不同结构的 FFT 实现）可以用 e-graph 统一表示，避免冗余搜索
2. **Grammar-based 表示适用于结构化算法**：通信协议和信号处理流程可以用 CFG 表示，e-graph 在此基础上挖掘等价变体
3. **E-graph 的效率优于显式枚举**：在基带算法搜索中，如果搜索空间涉及大量数学恒等式（如 log 恒等式、三角函数恒等式），e-graph 可指数级减少搜索量
4. **理论分析的价值**：EGG-SR 提供了 regret bound 和方差降低的理论保证，这类分析在 communication algorithm discovery 中同样有价值
5. **三种方法的统一框架**：将等价性嵌入不同学习范式的统一方式，可以迁移到通信算法发现的多个搜索策略

## 可迁移到通信或基带算法的方式
1. **通信检测算法等价表示**：用 e-graph 表示 MIMO 检测中的等价数学形式（如 ZF、MMSE、SIC 之间的等价性），加速搜索
2. **译码算法的符号等价性**：将 LDPC 译码器不同实现（min-sum vs. sum-product, layered vs. flooding）用 e-graph 编码等价性
3. **FFT/DFT 实现的等价性**：Cooley-Tukey FFT、Good-Thomas DFT、Winograd FFT 的等价性可用 e-graph 表示，自动生成最优分解
4. **滤波器结构等价性**：直接型、级联型、并联型 IIR 滤波器实现的等价性，结合硬件约束做 cost-based extraction
5. **混合使用 CliffSearch + EGG-SR**：CliffSearch 提供进化框架，EGG-SR 提供内部等价性推理，减少冗余探索

## 局限
1. **Rewrite rules 集需要预定义**：系统依赖人工提供的数学恒等式集合，不完整的规则集会漏掉等价关系
2. **e-graph 构建的复杂性**：构建 e-graph 和 equality saturation 的计算开销在复杂表达式上可能显著
3. **仅支持 grammar-based 表示**：不直接支持 SymNet 等层式网络结构
4. **实验规模有限**：实验中的表达式复杂度相对较低（最多 ~n=80 变量），对高度复杂算法的可扩展性未验证
5. **LLM 实验弱**：Egg-LLM 的提升相对较小（仅通过 prompt 反馈等价表达式），不如 MCTS/DRL 改进显著
6. **系数处理**：e-graph 不处理系数数值等价性（如 2+2 和 4），仅处理符号结构等价性

## 可能复现实验
1. 在低维符号回归 benchmark（sincos 数据集）上复现 Egg-MCTS 的搜索树加速
2. 验证 e-graph 的内存节省效果（log 和 sin 扩展场景）
3. 比较 Egg-DRL vs. DRL 的梯度方差（文中 Fig 3 的实证）

## 可能研究想法
1. **Egg-CliffSearch**：将 e-graph 嵌入 CliffSearch 的 reviewer 中，使 reviewer 能识别符号等价的算法设计并合并/去重
2. **E-graph for baseband pipeline**：用 e-graph 表示完整的基带接收机 pipeline（各种组合的等价性），在给定约束做 cost-based extraction
3. **基于 e-graph 的通信检测器搜索**：在 MIMO 检测空间中，用 grammar + rewrite rules 自动生成等价检测器族

## 推荐后续动作
精读 / 加入 benchmark（ICLR 2026 工作，符号等价性的方法有价值，可引入到通信算法发现的搜索空间约简中）
