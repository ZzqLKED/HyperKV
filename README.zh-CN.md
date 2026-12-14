<p align="center">
  <img src="assets/hyperkv.png" width="100%" alt="HyperKV — Training-free KV cache compression with dynamic hypergraphs. AAAI 2027, Xiamen University.">
</p>

<h3 align="center">HyperKV: Dynamic Hypergraph-Based KV Cache Compression for Large Language Models</h3>

<p align="center">
  Ziqiang Zhang<sup>*</sup> &nbsp;·&nbsp; Yugen Qiu<sup>*</sup> &nbsp;·&nbsp; Hong Liu &nbsp;·&nbsp; Liujuan Cao<sup>†</sup><br>
  <sub>Xiamen University &nbsp; · &nbsp; * Equal contribution &nbsp; · &nbsp; † Corresponding author</sub>
</p>

<p align="center">
  <a href="#方法">方法</a> &nbsp;·&nbsp;
  <a href="#实验结果">实验结果</a> &nbsp;·&nbsp;
  <a href="results/README.md">实验数据</a> &nbsp;·&nbsp;
  <a href="#引用">引用</a> &nbsp;·&nbsp;
  <a href="README.md">English</a>
</p>

**当前注意力很低的 token，值得继续留在 KV 缓存里吗？** 有些 token 在生成初期几乎无人关注，直到上百步后才成为推理的关键。HyperKV 除了看最近的注意力，还会追踪相似键所在群组的历史活跃程度，让这类 token 有第二次被保留的机会。

**发布进度** · 论文已被 AAAI 2027 接收。[实验结果表](results/README.md) 现已提供，计划在论文正式发表时公开方法实现和评测脚本。

![LongBench 四组实验均有提升。在 128K 上下文中，每个 token 的解码耗时从 80.5 毫秒降至 29.2 毫秒。](assets/results.png)

## 方法

[![HyperKV 的超图映射、双信号评分和两阶段缓存保留流程](assets/framework.png)](assets/framework.png)

1. **将相似的键分组。** 每个 KV 头分别将 RoPE 之前的键向量映射到 8 张哈希表中。每个桶对应一条超边，一个 token 可以同时属于多个相互重叠的群组。
2. **跟踪群组活跃度。** 每次压缩时，累积桶内成员获得的注意力，再根据桶内成员数量归一化，减小大桶的天然优势。最后通过 LogSumExp 聚合各张表的证据。
3. **分两轮保留。** 先保护最近 8 个 token，再用一半剩余预算保留近期注意力最高的 token。最后按结构分数从尚未入选的候选中补齐预算。

<details>
<summary><b>为什么值得保留暂时沉寂的 token？</b> 查看 256 步内的注意力变化</summary>

<p align="center"><img src="assets/attention.png" width="78%" alt="R1-Llama-8B 上三个提示词 token 的注意力峰值出现在不同时间。"></p>

Token A 在早期几乎没有获得注意力，直到第 130 步左右才出现明显峰值。如果只依据早期窗口做淘汰决策，它可能早已离开缓存。

</details>

## 实验结果

### LongBench

在两种模型、两档预算的四组设置中，HyperKV 相对主文表 1 每组最强的淘汰基线平均提升 **3.03 分**。每个分数为 16 个任务的平均值。Full KV 表示保留完整缓存。

| 模型 | 缓存预算 | Full KV | 最强基线 | HyperKV | 提升 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| R1-Llama-8B | 512 | 40.46 | DefensiveKV 28.02 | **31.10** | +3.08 |
| R1-Llama-8B | 1,024 | 40.46 | DefensiveKV 33.49 | **35.91** | +2.42 |
| R1-Qwen-14B | 512 | 45.77 | DefensiveKV 33.42 | **37.15** | +3.73 |
| R1-Qwen-14B | 1,024 | 45.77 | CAKE 38.69 | **41.58** | +2.89 |

R1-Qwen-14B 在 1,024 个 token 的预算下保留了完整缓存得分的 **90.85%**。[分任务结果](results/longbench.csv) 也收录了附录中的 KeyDiff 和 R-KV 对照。

### 数学推理与检索

在 R1-Llama-8B 的 AIME-24 实验中，512 预算下 R-KV 领先（29.6 对 20.0），1,024 预算下 HyperKV 领先（37.1 对 34.2）。在 RULER 单针检索中，R1-Qwen-14B 使用 1,600 个缓存位置时，HyperKV 得分 **89.5**，主文表 3 最强淘汰基线为 **76.5**。

[数学推理](results/reasoning.csv) · [检索](results/retrieval.csv) · [消融实验](results/ablation.csv)

<details>
<summary><b>128K 上下文中的效率</b> 查看解码延迟与峰值显存</summary>

<p align="center"><img src="assets/scaling.png" width="88%" alt="16K 至 128K 上下文中，各方法的解码延迟与峰值显存。"></p>

在单张 A800 80 GB 上使用 R1-Llama-8B，缓存预算为 12.5% 时，HyperKV 将每个 token 的解码耗时从完整缓存的 80.5 毫秒降至 29.2 毫秒。**2.76 倍**加速包含周期性重压缩开销，仅指解码阶段。128K 时，HyperKV 的峰值显存为 **17.14 GB**。

</details>

## 引用

[下载 BibTeX](citation.bib) · AAAI 2027 已接收

```bibtex
@inproceedings{zhang2027hyperkv,
  title     = {{HyperKV}: Dynamic Hypergraph-Based {KV} Cache Compression for Large Language Models},
  author    = {Zhang, Ziqiang and Qiu, Yugen and Liu, Hong and Cao, Liujuan},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
