# AutoSINDy: Discovery of Nonlinear Dynamics with Automated Basis Function Generation

## 基本信息
Authors: Mohammad Amin Basiri, Charles Nicholson (University of Oklahoma)
Venue / Source: arXiv:2605.09696
Date: 2026-05-10
Link: https://arxiv.org/abs/2605.09696
Code: 未提供
Local PDF: workspace/papers/pdf/2026_arXiv_Basiri_AutoSINDy.pdf (待下载)

## 一句话总结
AutoSINDy 是一个 "Discovery-then-Solve" 混合框架，先用 PySR（符号回归）从 bootstrapped 数据块中发现候选函数形式，经扩普、分解、共线性分析（VIF）构建紧凑库，再用 SINDy 稀疏回归识别最终控制方程，达到 92.8% 的 ground-truth 恢复率。

## 论文解决的问题
1. SINDy 方法的核心瓶颈：需要用户事先指定候选函数库（library），如果关键基函数被遗漏则方法失效
2. 扩充 library 引入大量共线性特征，破坏稀疏回归稳定性
3. 纯符号回归对噪声敏感、容易过拟合、产生数值不稳定的复杂方程
4. 无法在无先验知识的情况下自动构建最小而完备的函数库

## 方法核心
1. **核心洞察**：SR 不需要解决完整的发现问题，只需要"浮现"合理的候选函数形式，然后交给 SINDy 做稀疏选择

2. **Stage 1: Discover（PySR 符号挖掘）**：
   - 将训练数据划分为 K 个随机短窗口（chunked stochastic sampling）
   - 对每个 chunk 运行 PySR，收集 Pareto front 上所有表达式（非仅最高分一个）
   - Pareto harvest 确保包含正确的原子子项（哪怕完整表达式在某 chunk 上拟合差）
   - 约束：禁止嵌套三角函数（如 sin(sin(.))）

3. **Stage 2: Curate（多阶段库构建）**：
   - **Step 2a Decompose**：每个表达式分解为加法原子子项（additive atoms），去除常数系数前缀
   - **Step 2b Expand**：三种展开策略——Severe（完全多项式+三角展开）、Gentle（仅常数因子展开）、Hybrid（两者兼有）
   - **Step 2c Collinearity Pruning**：按复杂度排序，贪心前向选择，通过 Pearson 相关系数阈值（rho_max）筛选非共线性特征
   - 强制 simplicity bias：简单表达式总是先于复杂表达式被考虑

4. **Stage 3: Identify（集成 SINDy）**：
   - 使用 Ensemble-SINDy（bootstrap aggregating + 硬阈值 inclusion probability）
   - 默认 inclusion threshold: kappa=0.80
   - optimizer: STLSQ（sequentially thresholded least squares）或 SR3

5. **Pipeline 可配置性**：
   - 三种 expansion strategy（severe/gentle/hybrid）
   - 可调节的 chunk 大小、bootstrap 数量、相关性阈值
   - 支持 PySINDy 中的多种 optimizer

## 它发现/生成/证明/综合了什么
1. **实验设置**：在多个规范非线性系统上测试（oscillatory, limit-cycle, chaotic），多种噪声水平
2. **Ground-truth 恢复率 92.8%**（所有 trial 平均），即使在高噪声下
3. 与标准 SINDy（enriched polynomial-Fourier library）和独立 SR 比较：
   - 更高的预测精度
   - 更好的 unseen trajectory 泛化
   - 显著更低的符号复杂度
4. **关键优势**：无需事先了解系统的数学形式即可自动构建合适的基函数库
5. **紧凑库对比**：AutoSINDy 生成的库比 equally-enriched 库更小但更有效（因为移除了共线性项）

## Neural-symbolic / theorem proving / program synthesis 成分
- **符号回归**（PySR）作为前端挖掘器：程序合成风格，在表达式树空间进行进化搜索
- **SINDy**作为后端选择器：稀疏回归，需要数值矩阵操作
- **Pipeline 设计**：符号方法（遗传编程）产生离散候选，数值方法（稀疏回归）做连续参数选择
- **不是 theorem proving**，但 collinearity pruning 的形式化过程类似于 symbolic reasoning
- **假设-验证循环**：SR 提出假设（候选方程形式），SINDy 通过数据验证和选择

## 硬件 / EDA / CIM / PIM 成分
- 论文不涉及硬件
- 但发现的 ODE 可用于硬件系统建模（如从仿真数据中发现振荡器、PLL、DCDC 的动态方程）
- SINDy 思想可迁移到硬件行为模型提取

## 与现有工作区论文的关系
前置工作：
- SINDy (Brunton et al. 2016)：稀疏非线性动力学识别
- E-SINDy (Fasel et al. 2022)：bootstrap ensemble SINDy
- PySR (Cranmer 2023)：高性能符号回归工具
- SR3 (Zheng et al. 2019)：稀疏松弛正则化回归

相似工作：
- SINDy-PI (Kaheman et al. 2020)：implicit SINDy
- Autoencoder-SINDy (Champion et al. 2019)：联合学习坐标变换和稀疏方程

可能形成对比的工作：
- LGF (Latent Grammar Flow)：grammar-based ODE 发现，不依赖 SINDy
- EGG-SR：通用符号回归，非专门 ODE 发现
- DVISR：贝叶斯 SR，非 ODE 专门

可作为 baseline 的工作：
- AutoSINDy 自身可作为通信系统 ODE 发现的 baseline

## 对用户研究方向的启发
1. **"Discovery-then-Solve" 分离范式**：符号探索 + 稀疏选择的分离是算法发现的核心设计模式。在通信算法中：SR 搜索算法结构，SINDy 选择最优变体
2. **Chunked stochastic sampling**：对数据随机分块运行 SR 再合并，是处理大规模数据的高效策略，通信基带测试通常有大量数据可用
3. **Pareto harvest**：不只是最高分表达式，收集 Pareto front 上所有候选。意味着在通信算法搜索中应保留不同复杂度-性能折中的候选
4. **Collinearity pruning**：在构建函数库时关注特征独立性，在通信特征提取（如信道特征）中有直接应用
5. **Bootstrap ensemble + hard threshold**：减少随机性影响，提高鲁棒性

## 可迁移到通信或基带算法的方式
1. **信道估计的 ODE 发现**：从实际信道测量数据中发现信道的符号动态方程（如 Jakes 模型、Rayleigh 衰落的闭式表示）
2. **均衡器系数方程发现**：从均衡器训练数据中发现最优系数与信道条件的解析关系
3. **自动构建非线性失真模型**：用 SR 发现 PA 非线性、IQ 不平衡的符号模型，用 SINDy 选择最紧凑的表示
4. **检测器性能建模**：发现 MIMO 检测器 BER 与 SNR、信道条件数、天线数的符号函数关系

## 局限
1. **PySR 瓶颈**：Stage 1 仍然是计算密集型的（遗传编程），对高维系统可能不够快
2. **Expansion 策略选择敏感**：severe/gentle/hybrid 的选择影响最终库质量，没有自动选择机制
3. **仅限 ODE（时域）**：不直接支持 PDE 发现，虽然可通过类似 PDE-FIND 扩展
4. **依赖 PySR 的 Pareto front 质量**：如果 PySR 未发现正确的原子子项，后续步骤无法恢复
5. **三阶段 pipeline 复杂**：涉及多个组件和超参数，端到端调优困难
6. **静态库构建**：库在 Stage 2 固定，不能针对不同区域动态调整

## 可能复现实验
1. 在 Lorenz 系统上复现 AutoSINDy 并比较与标准 SINDy 的恢复率差异
2. 测试不同 expansion strategy（severe vs gentle vs hybrid）对恢复率的影响
3. 验证 collinearity pruning 的 VIF 阈值敏感性

## 可能研究想法
1. **AutoSINDy-for-DSP**：将 AutoSINDy 迁移到数字信号处理中，从通信波形数据发现调制/解调的符号数学模型
2. **Communication-channel SINDy**：构建通信信道的 SINDy 库（包含多径、多普勒、非线性的基函数）
3. **CliffSearch + AutoSINDy**：CliffSearch 做算法结构进化，AutoSINDy 做内部模型发现——在通信问题中联合使用
4. **多阶段发现的扩展**：将 Discovery-then-Solve 推广到 Algorithm-Discovery-then-Formal-Verification 范式

## 推荐后续动作
精读（Discovery-then-Solve 范式对通信算法发现很有启发，其分阶段设计（先 SR 发现候选 -> 后稀疏选择）可以直接迁移到通信算法的自动设计中）
