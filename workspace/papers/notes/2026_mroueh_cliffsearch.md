# CliffSearch: Structured Agentic Co-Evolution over Theory and Code for Scientific Algorithm Discovery

## 基本信息
Authors: Youssef Mroueh, Carlos Fonseca, Brian Belgodere, David Cox (IBM Research)
Venue / Source: arXiv:2604.01210
Date: 2026-04-02
Link: https://arxiv.org/abs/2604.01210
Code: https://cliffsearch.ai (full run artifacts)
Local PDF: workspace/papers/pdf/2026_arXiv_Mroueh_CliffSearch.pdf (待下载)

## 一句话总结
CliffSearch 是一个将 LLM agent 作为进化算子（reviewer、pair selector、crossover、exploration mutation、correction mutation）的结构化科学算法发现框架，每个候选节点是携带 summary_md + theory_content + code_content 的结构化 artifact，reviewer 的正确性/原创性判断是硬选择门（hard selection gates），在 transformer hyper-connection 进化中发现 Givens 正交流形和 Poincare 双曲分支。

## 论文解决的问题
1. 现有 LLM-guided 搜索系统通常只优化 code-only 的 artifact，缺乏科学结构（可追溯性差）
2. Benchmark 得分高不一定意味着有效：高分数可能与弱原创性或脆弱正确性共存
3. 单一无差别的 mutation 策略混淆了广泛探索和有针对修复这两个不同目标
4. 科学算法发现需要可解释性和正确性优先于最大化候选吞吐量

## 方法核心
1. **结构化 Artifact（节点表示）**：每个节点是严格的 JSON artifact，包含 summary_md（设计原理简述）、theory_content（科学理论内容）、code_content（可执行代码）。支持两种模式：theory+code（两个都优化）和 code_only（theory 为空但 summary_md 仍有设计说明）。
2. **五个 LLM Agent 角色**：
   - **Reviewer**：评估正确性（correctness_score）和原创性（originality_score），附带叙述性证据。输出是硬选择门（hard gate）。
   - **Pair Selector**：消费 winner 的 summary-only 视图，输出父节点对列表。
   - **Crossover**：接收两个父节点 payload，生成一个子节点的 payload（含 summary、theory、code）。
   - **Exploration Mutation**：novelty-seeking，能从相邻科学领域导入机制，目标是增加新颖性。
   - **Correction Mutation**：evidence-guided repair，对不正确或弱得分的节点进行有针对修复。
3. **Winner 规则**：节点必须同时通过 reviewer 正确性门（correct=1）和原创性门（original=1），且 directional score 高于代际中位数，才成为 winner。
4. **代际组成**：winners 进入 pairing/crossover；correct-but-non-original 节点路由到 exploration mutation；incorrect 或 weak-score 节点路由到 correction mutation。
5. **运行时契约**：所有 agent 接口是严格 JSON contract，agent 调用无工具执行权限（tool-free），生成的代码只在 benchmark adapter 内执行。
6. **分布式执行**：支持多 island 异步进化、migrant 交换。

## 它发现/生成/证明/综合了什么
1. **Transformer Hyper-connection 进化**（theory+code mode）：
   - 发现从 dense/permutation-based 超连接转向新的几何控制律：Poincare-ball 双曲层次、Givens 参数化正交传输、Grassmannian 子空间选择
   - 最佳节点 H2（GrassmannianSubspace）达到 mean validation loss 1.6935
   - A2 节点（GivensHyperbolic crossover）达到 1.7683
   - 人工审计确认：Givens/SO(4) 家族是最清晰的 novelty 候选，不是简单检索已知文献
2. **Code-only mode 发现**（更激进）：
   - 发现 GivensOrthogonalManifoldHC（生成0代，loss 5.2677）和 PoincareHC（生成1代，loss 0.0085）
   - PoincareHC 是真正的内在流形聚合（gyro-midpoint），而非仅几何评分
   - 最终 PoincareGivensHybridHC 达到 mean validation loss 0.00733
   - 将 Givens 用于 width transport，Poincare 用于 curvature-aware depth modulation
3. **Optimizer 发现**（nanoGPT 固定栈）：
   - short-json code-only 发现 MuonSophiaV3_CosGate (loss 1.7659)
   - short-json theory+code 发现 MuonCausalMomentum (loss 1.7782)
   - workflow-v2 prompts 产生更严格的 reviewer 但不能发现超越 seed 的 optimizer
4. **Native optimizer ablation**：code-only 模式平均产生 18.25 reviewer-valid 非 seed 节点/run，theory+code 为 8.5；最佳为 CautiousAdamProj (loss 0.4261)

## Neural-symbolic / theorem proving / program synthesis 成分
- **核心是程序合成**：LLM agent 合成可执行的算法代码（PyTorch 模块）
- **科学发现形式**：不是传统 theorem proving，而是 algorithmic discovery（算法假设-实现-测试-修订的循环）
- **Reviewer 的角色**：类似形式验证中的 verifier，但作用于科学正确性和原创性（非形式化判断）
- **Crossover 操作**：在 theory+code 层面合并两个父节点的设计理念，是神经符号系统的典型操作
- **搜索空间表示**：理论（自然语言）+ 代码（形式化）的结构化 artifact 是一种 hybrid representation

## 硬件 / EDA / CIM / PIM 成分
- 论文本身不涉及硬件设计
- 但方法论可直接迁移到：硬件架构搜索、RTL 设计空间探索、MLIR pass 排序发现
- 超连接进化的对象是 transformer 架构中的 residual mixing 模块，类似 hardware-software co-design 中的 connectivity pattern 搜索

## 与现有工作区论文的关系
前置工作：
- FunSearch、AEL、EoH、ReEvo、AlphaEvolve（LLM-driven algorithm discovery baseline）
- HC、mHC、mHC-lite（hyper-connection 进化前的起点）
- DeepEvolve（external knowledge retrieval + 跨文件编辑）和 Algorithmist（proof-first multi-agent）

相似工作：
- AlphaEvolve（OpenEvolve）：但 CliffSearch 强调 artifact structure 和 reviewer hard gates
- OProver（agentic formal theorem proving）：不同领域但同样是 agent-based 迭代验证

可能形成对比的工作：
- Goedel-Prover-V2 / Seed-Prover 1.5：形式定理证明 vs. 算法发现，但 agentic RL + verifier feedback 的结构是相通的
- PySR / EGG-SR：符号回归方法，比 CliffSearch 更注重方程形式而非可执行算法模块

可作为 baseline 的工作：
- FunSearch（code-only LLM-guided search）
- EoH（Evolutionary Optimization of Heuristics）

## 对用户研究方向的启发
1. **算法发现的形式化框架**：CliffSearch 的结构化 artifact（theory + code + summary）是科学算法发现的黄金标准，可借鉴到通信算法发现中：theory 对应算法原理/数学推导，code 对应可综合/可仿真实现，summary 对应算法简述
2. **Reviewer 作为验证器**：将 reviewer 改造成形式验证器（如使用 Lean/Mizar 对算法属性做形式化验证）可以使发现过程更可靠
3. **探索-修正分离的 mutation 策略**：这种设计在通信算法搜索中同样适用——探索 mutation 可以从相邻调制/编码方案导入思想，修正 mutation 修复实现中的错误
4. **Population-based 进化 vs. 单轮优化**：多候选并行进化 + 硬选择门 + 精英保留机制，比单次 LLM 生成更可靠
5. **分布式 island 模型**：多 island 异步进化 + 迁移策略，适合大规模通信基带算法搜索

## 可迁移到通信或基带算法的方式
1. **MIMO 检测算法发现**：每个节点是一个 MIMO 检测算法的 theory+code（如近似消息传递变体），reviewer 验证正确性和复杂度优势，loss 为 BER/FER
2. **信道估计 / 译码算法进化**：进化 LDPC 译码器、polar 译码器、MMSE 估计器的结构化算法变体
3. **基带信号处理 pipeline 发现**：针对特定信道模型的完整接收机链路进化（同步+信道估计+均衡+译码）
4. **Code-only mode 对硬件部署友好**：可以用 code_only mode，summary 记录设计理念、code 生成可综合 HLS C++/SystemC
5. **相邻域导入**：将优化器发现中的 Muon/Sophia 思想迁移到自适应均衡器参数更新规则

## 局限
1. **计算成本**：虽然 agent 调用成本低（<$10），但 benchmark 执行耗时长（nanoGPT 训练多个 seed）
2. **Reviewer 的可靠性**：LLM-as-reviewer 对正确性和原创性的判断是主观的、可能误差（文中 workflow-v2 reviewer 有时"过度严格"）
3. **原创性评估的混淆**：code-only mode 的 PoincareHC 的 gyro-midpoint 在注意力文献中已知，是 placement 的创新而非基础创新
4. **单 island 实验规模小**：population=8, generation=3，搜索空间覆盖有限
5. **无理论保证**：不像 EGG-SR 有 regret bound，CliffSearch 没有收敛性保证
6. **Prompt 工程敏感性**：short_json vs workflow_v2 的结果差异大，提示框架对 prompt 设计高度敏感

## 可能复现实验
1. 在 MIMO 检测任务上独立复现 CliffSearch pipeline（population=8, g=3, theory+code mode）
2. 检验 reviewer 的正确性判断与真实仿真结果之间的一致性
3. 在 optimizer discovery 任务上比较 CliffSearch vs. FunSearch + EoH baseline

## 可能研究想法
1. **FormalVerifier-CliffSearch**：用 Lean 或 Z3 替代 LLM reviewer 做正确性验证，对可形式化的算法属性做硬验证
2. **Hardware-aware CliffSearch**：在 reward 函数中加入硬件资源/延迟/功耗约束，进化适合特定加速器架构的通信算法
3. **CliffSearch for MLIR pass ordering**：每个节点是 MLIR pass pipeline 的 theory+code，benchmark 是编译后延迟/面积
4. **Multi-objective reviewer**：同时评估正确性、复杂度、硬件友好性、泛化性等多个维度的 reviewer 设计

## 推荐后续动作
精读 / 暂存（用户研究方向的直接参考价值高，值得精读，特别关注其 agent 角色设计和 reviewer 硬门机制）
