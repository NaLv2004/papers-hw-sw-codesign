# Research Ideas

- 证明驱动的消息传递规则发现：用 Lean/SMT 表达收敛性、不变量和对称性，结合 Goedel-Prover-V2 风格 verifier-guided self-correction 搜索 detector/decoder 更新规则。
- 面向基带 kernel 的 CLEVER 风格 benchmark：把规格生成、实现生成和机器检查拆开，建立 detector/FFT/LLR kernel 的 verified generation 数据集。
- CPPL-style 受限硬件 IR：先设计面向 message passing / FFT / equalizer 的结构化硬件 IR，再让模型生成，避免直接 Verilog。
- MLIR 等价验证驱动的 baseband lowering：在通信 DSL -> MLIR -> CIRCT 链路中加入 formal equivalence checking。
- test-time transduction for iterative algorithms：用极端信道、量化边界和失败样本作为查询集，裁剪 detector/decoder 假设空间。
