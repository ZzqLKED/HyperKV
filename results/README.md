# HyperKV benchmark data

These CSV files contain aggregate scores transcribed from the paper and technical appendix. They contain no per-example model outputs. [English overview](../README.md) · [中文介绍](../README.zh-CN.md)

| File | Coverage | Source |
| --- | --- | --- |
| [LongBench](longbench.csv) | 16 tasks and their mean, 512 and 1,024 tokens | Main Table 1 and Appendix Table 1 |
| [Reasoning](reasoning.csv) | MATH-500 and AIME-24, 512 and 1,024 tokens | Main Table 2 and Appendix Table 2 |
| [Retrieval](retrieval.csv) | RULER at 16K, 1,600 and 3,200 tokens | Main Table 3 |
| [Ablation](ablation.csv) | Multi-document QA, R1-Llama-8B at 1,024 tokens | Main Table 4 |
| [Efficiency](efficiency.csv) | Mean milliseconds per decoded token at 128K | Main Figure 7 and Efficiency Test |

## Reading the tables

- R1-Llama-8B and R1-Qwen-14B refer to DeepSeek-R1-Distill-Llama-8B and DeepSeek-R1-Distill-Qwen-14B.
- Full KV is the uncompressed reference. For LongBench it appears once per model. For reasoning and retrieval the reference is repeated for each comparison budget.
- The LongBench columns follow the order and abbreviations of Table 1. HyperKV's mean gain is (3.08 + 2.42 + 3.73 + 2.89) / 4 = 3.03 points. The comparison uses the strongest of StreamingLLM, SnapKV, CAKE, OBCache and DefensiveKV in each setting.
- KeyDiff and R-KV were additionally evaluated on R1-Llama-8B. KeyDiff is the authors' reproduction. The source column separates these results from the main comparisons. Shared Full KV and HyperKV rows are listed once.
- sNIAH and mNIAH refer to single-needle and multi-needle retrieval. Their reported scores have different scales. Read mNIAH as the original Table 3 score, not a percentage.
- The latency measurement averages a 128-token interval including periodic recompression. Hardware was one NVIDIA A800 80 GB. The ratio 80.5 / 29.2 gives 2.76× after rounding.
