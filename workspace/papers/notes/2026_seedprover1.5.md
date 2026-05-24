# Seed-Prover 1.5: Mastering Undergraduate-Level Theorem Proving via Learning from Experience

## 基本信息
Authors: ByteDance Seed AI4Math 团队
Venue / Source: arXiv:2512.17260
Date: 2025-12-19
Link: https://arxiv.org/abs/2512.17260
Code: https://github.com/ByteDance-Seed/Seed-Prover
Model: Doubao-Seedprover-1.5
Local PDF: workspace/papers/pdf/2026_arXiv_ByteDance_SeedProver1.5.pdf (待下载)

## 一句话总结
Seed-Prover 1.5 是一个通过大规模 agentic RL 训练的形式定理证明模型，agentic prover 动态调整与 Lean 的交互粒度（lemma 级验证而非逐 tactic 或全量代码），配合 sketch model（Rubric RL 训练）将自然语言证明转化为 Lean sketch 实现 test-time scaling，在 PutnamBench 达到 88%、Fate-H 80%、Fate-X 33% 的解决率。

## 论文解决的问题
1. 形式定理证明（使用 Lean）在本科及更高难度问题上仍然挑战重重且计算开销巨大
2. 步骤级（step-level）交互过于频繁（每 tactic 一次交互），全量证明（whole-proof）交互太少（只在最后一次性编译），都不是最优交互范式
3. 天然语言证明已经取得很大进步（LLM），如何有效利用 NL 证明来辅助和加速形式化证明
4. 如何在 Lean 环境中做大规模 agentic RL 训练来让模型学会最优工具使用策略
5. 如何实现 test-time scaling——让形式证明的计算投入与解决率呈对数线性增长

## 方法核心
1. **Agentic Prover（核心创新）**：
   - 不是 step-level（逐 tactic 交互）也不是 whole-proof（一次性生成全部代码），而是 lemma-level 的增量验证
   - 每次只输入一个 lemma 给 Lean 编译，验证通过的 lemma 缓存在上下文并转换为 axiom
   - 提供三类工具：Lean 验证（LooKeng REPL）、Mathlib 语义搜索、Python 执行
   - 支持单轮内多次工具调用，无调用次数或顺序限制（最大 28 次工具调用 / 64K 上下文）
   - 交互轨迹：NL reasoning -> tool call -> tool response -> NL reasoning -> ...

2. **Agentic Prover 的后训练**：
   - **Cold Start SFT**：从 Seed-Prover 1.0 出发，用合成数据微调使模型学会工具调用模式
   - **RL Training (VAPO)**：在 Lean 环境中做大规模 RL，outcome-based 奖励（+1 证明成功，-1 失败）
   - 训练集来自公开数据集 + 内部形式化数学教材（GTM）
   - 基于难度过滤：移除模型轻易证明（>3次成功）和完全无法证明的样本，聚焦在"恰好有难度"的样本
   - 使用 ReTool-like 方法实现工具集成的 RL

3. **Sketch Model**：
   - 用 Rubric RL 训练，将自然语言证明转化为 lemma-style Lean sketch
   - 奖励函数：R = +1 if (N_lemmas >= 3 AND S_FL >= 0 AND S_NL >= 0.7)，否则 -1
   - S_FL：Lean 编译验证结果；S_NL：LLM-as-Judge Rubric 评估 lemma 的数学正确性（使用 Long CoT）
   - Sketch 将原问题分解为 N 个独立 lemma 子问题

4. **Test-Time Scaling Workflow**：
   - 三个 Agent 协同：Natural Language Prover（初版自然语言证明）-> Sketch Model（转为 Lean sketch）-> Agentic Lean Prover（逐个验证 lemma）
   - 对未证明的 lemma 递归做"NL proof -> Lean sketch"分解
   - 被反驳的 lemma 返回 Sketch Model 修改
   - 支持并行验证子 lemma
   - 搜索深度最多 4 层（可扩展到 8 层）

## 它发现/生成/证明/综合了什么
1. **Benchmark 结果**：
   - PutnamBench: 88%（580/660），远超 AlphaProof (56.1%)、Hilbert (70%)、Aleph Prover (75.8%)
   - Fate-H (graduate): 80%，Fate-X (PhD): 33%
   - CombiBench: 48%
   - Putnam 2025: 9 小时内解决 11/12 题
   - IMO 2025: 5/6 题（P2 由 Seed-Geometry 解决）

2. **RL 训练行为分析**：
   - 训练准确率从 ~50% 提升到 ~90%（1200 steps）
   - 平均工具调用次数从 ~15 降至 ~10（更高效）
   - 平均序列长度从 ~28K 降至 ~17K tokens
   - 长序列（32K-64K）的得分在处理后期仍然有提升，但负分仍然存在 -> 长上下文推理仍然具有挑战性
   - 搜索工具调用分布变化：后期 checkpoint 减少搜索，更多内部化知识

3. **Test-time Scaling**：
   - 投入更多计算（搜索宽度 + 深度），解决率呈对数线性增长
   - 大部分问题在头几小时内解决，长尾问题需要更长时间

4. **Erdos 问题集**：解决了 15 个相对简单的 Erdos 问题，但部分由于误解形式化

## Neural-symbolic / theorem proving / program synthesis 成分
- **核心是 formal theorem proving**：在 Lean 4 环境中证明数学定理
- **Agentic 架构**：动态推理 -> 工具调用 -> 反馈循环的神经符号系统
- **Sketch model**：连接自然语言和形式语言的桥梁（autoformalization）
- **RL + Verifier**：Lean 提供 ground-truth feedback，形成完全可验证的 RL 环境
- **Mathlib 语义搜索**：利用 embedding-based retrieval 做相关定理检索，属于神经符号混合操作
- **Rubric RL**：LLM-as-Judge 评估 lemma 质量，非形式化但结构化的奖励信号

## 硬件 / EDA / CIM / PIM 成分
- 论文本身不涉及硬件
- 但方法中的 "定理自动证明" 可迁移到硬件验证：RTL 形式化验证、等价性检查、property checking 都可以使用类似 agentic prover
- 特别是 Event-B Agent、CLEVER 等工作已经在做这个方向

## 与现有工作区论文的关系
前置工作：
- Seed-Prover 1.0（同一团队的先前工作）
- AlphaProof (Hubert et al. 2025)：step-level Lean prover + RL
- DeepSeek-Prover-V2：subgoal decomposition + RL
- Goedel-Prover-V2：scaffolded data synthesis + self-correction

相似工作：
- Hilbert Prover (Varambally et al. 2025)：NL reasoning + Lean verification 的混合
- OProver (Ma et al. 2026)：agentic formal theorem proving 的统一框架
- DeepSeek-Prover-V1.5：proof assistant feedback + RL + MCTS

可能形成对比的工作：
- CLEVER (Thakur et al. 2025)：verified code generation，非定理证明但类似思路
- Event-B Agent：formal model synthesis，不同形式化系统
- CPPL / PROV：硬件验证中的形式化方法

可作为 baseline 的工作：
- Seed-Prover 1.5 是 SOTA formal theorem prover，可作为 form verification 方向的强 baseline

## 对用户研究方向的启发
1. **Agentic 交互策略的通用价值**：lemma 级的增量验证比 step-level 或 whole-proof 更适合算法验证——通信算法也可以分解为子模块逐步验证
2. **Lean 作为 verifier 的思路**：虽然不是直接可迁移到通信算法，但将形式验证器集成到 RL 获取 ground-truth feedback 的范式是通用的
3. **Test-time scaling 的对数线性关系**：在通信算法搜索中也可以建立类似的计算-性能缩放曲线，指导资源分配
4. **NL + formal 的桥接**：Sketch model 将自然语言描述转化为形式化表示，通信算法也可用类似方式（从论文描述到形式化规范）
5. **Rubric RL**：LLM-as-Judge 评估 lemma 质量，可迁移到通信场景中用 LLM 评估算法设计的合理性

## 可迁移到通信或基带算法的方式
1. **通信算法的形式化验证**：用类似 agentic prover 的方法在形式化框架（如 HOL4/Coq）中验证通信算法的正确性（如检测器的误差界、译码器的收敛性）
2. **Sketch model for 通信算法**：从自然语言描述的通信算法（如论文）自动生成形式化算法规范
3. **Agentic baseband verifier**：自动搜索 Mathlib 中相关定理来验证基带算法的数学属性
4. **Test-time scaling for algorithm search**：在 CliffSearch 或类似框架中，投入更多计算（更多代、更大种群）与算法质量建立缩放曲线
5. **RL + Verifier 范式**：在通信算法发现中使用 MATLAB/Simulink 仿真作为 verifier，进行 agentic RL 训练

## 局限
1. **计算开销巨大**：虽然优于 AlphaProof 的 500 TPU-days/problem，但仍需 ~10 H20-days/problem
2. **依赖 Mathlib**：形式化证明严重依赖 Mathlib 库的存在性，对通信算法来说等价于需要大规模的通信算法形式化库
3. **Erdos 问题表现有限**：对真正的数学前沿问题贡献有限，说明方法还做不到真正的研究级证明
4. **NL prover 质量瓶颈**：整体 workflow 依赖 NL prover 的初始自然语言证明质量
5. **形式化验证的"依赖问题"**：前沿数学研究需要合成多篇论文的见解，当前方法无法解决
6. **Lean 版本锁定**：锁定在 Mathlib v4.22.0，跨版本迁移需要大量工作

## 可能复现实验
1. 使用开放的 Lean 环境和 Seed-Prover 仓库复现 PutnamBench 上的部分结果
2. 比较 agentic prover vs. step-level prover vs. whole-proof prover 在相同预算下的表现
3. 分析 RL 过程中工具调用频率的变化与证明成功率的关系

## 可能研究想法
1. **FormalVerifier-for-Communication**：开发通信算法的形式化验证环境，类似 Lean for Math 但针对通信算法
2. **Agentic 算法验证器**：用类似 Seed-Prover 的 agent 架构验证检测器/译码器/信道估计器的数学性质（如无偏性、MSE 上界、收敛性）
3. **Sketch model for 通信论文**：将通信论文中的算法描述（NL）自动转化为可验证的形式化代码
4. **Rubric RL for 算法设计**：用 LLM-as-Judge 评估 agent 提出的算法设计的创新性和正确性，作为 CliffSearch reviewer 的改进

## 推荐后续动作
精读（Seed-Prover 1.5 代表了形式定理证明的 SOTA，其 agentic RL + sketch model + test-time scaling 的架构对算法发现中的验证和搜索有重要参考价值）
