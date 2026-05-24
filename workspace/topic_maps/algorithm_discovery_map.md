# Algorithm Discovery Map

## ????
- ????????????????? solver ??????????

## ??????
- Goedel-Prover-V2
- OProver
- Formalize, Don't Optimize
- Program Synthesis via Test-Time Transduction
- Natural Synthesis

## ????
- verifier feedback ??????????????
- ?? LLM ? Python heuristic??????? LLM ? formal / declarative solver representation??

## ????????
- ???? detector/decoder/message passing ?????

## 2026-05-24 更新: 算法发现扩展 (符号回归与方程发现)

### S级
- CliffSearch (Mroueh et al., IBM Research, arXiv:2604.01210): 智能体协同进化科学算法发现。LLM智能体作为进化算子，审校正确性/原创性作为硬选择门控。
- EGG-SR (Jiang et al., ICLR 2026, arXiv:2511.05849): 通过等式图嵌入符号等价性，加速MCTS/DRL/LLM的符号回归。

### A级
- DVISR (Butterworth et al., UCL, arXiv:2605.01067): 深度符号回归的贝叶斯变分推理扩展。表达式树和常数的后验分布。
- Latent Grammar Flow (Yu et al., ETH Zurich, arXiv:2604.16232): 基于文法的离散潜空间神经符号ODE发现，结合流模型。
- AutoSINDy (Basiri & Nicholson, U. Oklahoma, arXiv:2605.09696): 混合PySR+SINDy，自动基函数生成。92.8%恢复率。
- FePySR (Yu et al., Zhejiang U., arXiv:2605.12704): 符号回归的神经特征提取，两阶段框架缩减搜索空间。
