<p align="center">
  <img src="assets/hyperkv.png" width="100%" alt="HyperKV — Training-free KV cache compression with dynamic hypergraphs. AAAI 2027, Xiamen University.">
</p>

<h3 align="center">HyperKV: Dynamic Hypergraph-Based KV Cache Compression for Large Language Models</h3>

<p align="center">
  Ziqiang Zhang<sup>*</sup> &nbsp;·&nbsp; Yugen Qiu<sup>*</sup> &nbsp;·&nbsp; Hong Liu &nbsp;·&nbsp; Liujuan Cao<sup>†</sup><br>
  <sub>Xiamen University &nbsp; · &nbsp; * Equal contribution &nbsp; · &nbsp; † Corresponding author</sub>
</p>

<p align="center">
  <a href="#method">Method</a> &nbsp;·&nbsp;
  <a href="#results">Results</a> &nbsp;·&nbsp;
  <a href="results/README.md">Data</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a> &nbsp;·&nbsp;
  <a href="README.zh-CN.md">简体中文</a>
</p>

**Which tokens should stay in the KV cache when attention moves on?** A token that receives little attention now can become important hundreds of steps later. HyperKV keeps a second signal alongside recent attention. It tracks the activity of overlapping groups of similar keys, giving a quiet token another chance to stay in the cache.

**Release** · Accepted at AAAI 2027. The [benchmark tables](results/README.md) are available now. We plan to release the implementation and evaluation scripts upon publication.

![HyperKV gains 2.42 to 3.73 points over the best of five LongBench baselines. At 128K, per-token latency falls from 80.5 to 29.2 ms versus Full KV.](assets/results.png)

## Method

<p align="center"><a href="assets/framework.png"><img src="assets/framework.png" width="100%" alt="Keys enter multiple LSH tables. Attention updates the activity of overlapping buckets. Two rounds of selection fill the cache."></a></p>

1. **Group similar keys.** Each KV head hashes pre-RoPE keys into eight tables. Each bucket is a hyperedge, so one token can belong to several overlapping groups.
2. **Track activity.** At each compression step, each bucket accumulates the attention received by its members. Occupancy normalization limits the advantage of large groups. Log-sum-exp combines the evidence across tables.
3. **Fill the budget in two stages.** Protect the eight most recent tokens. Spend half of the remaining slots on high-attention tokens, then use structural scores to select from the remaining candidates.

<details>
<summary><b>Why keep a token that is quiet now?</b> &nbsp; View three attention traces</summary>

<p align="center"><img src="assets/attention.png" width="78%" alt="Three prompt tokens peak at different times over 256 decoding steps on R1-Llama-8B."></p>

Token A receives little attention early on and spikes around step 130. An eviction decision based only on early attention could discard it before that spike. The traces illustrate why future utility is difficult to infer from a single window.

</details>

## Results

### LongBench

HyperKV gains **3.03 points on average** over the strongest of the five eviction baselines in Table 1, selected separately for each model and budget. Scores average 16 tasks. Full KV uses the uncompressed cache.

| Model | Tokens | Full KV | Best baseline | HyperKV | Gain |
| :--- | ---: | ---: | ---: | ---: | ---: |
| R1-Llama-8B | 512 | 40.46 | DefensiveKV 28.02 | **31.10** | +3.08 |
| R1-Llama-8B | 1,024 | 40.46 | DefensiveKV 33.49 | **35.91** | +2.42 |
| R1-Qwen-14B | 512 | 45.77 | DefensiveKV 33.42 | **37.15** | +3.73 |
| R1-Qwen-14B | 1,024 | 45.77 | CAKE 38.69 | **41.58** | +2.89 |

At 1,024 tokens, R1-Qwen-14B retains **90.85%** of its full-cache score. [Per-task scores](results/longbench.csv) include the additional KeyDiff and R-KV comparisons from the appendix.

### Reasoning and retrieval

On AIME-24, the relative performance of HyperKV and R-KV changes with the budget. On R1-Llama-8B, R-KV leads at 512 tokens (29.6 vs. 20.0), while HyperKV leads at 1,024 (37.1 vs. 34.2). On RULER single-needle retrieval, R1-Qwen-14B scores **89.5** with 1,600 cache slots, compared with **76.5** for the best eviction baseline in Table 3.

[Reasoning scores](results/reasoning.csv) · [Retrieval scores](results/retrieval.csv) · [Ablations](results/ablation.csv)

<details>
<summary><b>Efficiency at 128K</b> &nbsp; Decode latency and peak memory</summary>

<p align="center"><img src="assets/scaling.png" width="88%" alt="Per-token latency and peak memory from 16K through 128K for Full KV, SnapKV, R-KV and HyperKV."></p>

With R1-Llama-8B on one 80 GB A800 and a 12.5% cache budget, per-token latency falls from 80.5 ms with Full KV to 29.2 ms with HyperKV. This **2.76×** speedup includes periodic recompression and applies to decoding only. Peak GPU memory with HyperKV is **17.14 GB** at 128K.

</details>

## Citation

[Download BibTeX](citation.bib) · Accepted at AAAI 2027

```bibtex
@inproceedings{zhang2027hyperkv,
  title     = {{HyperKV}: Dynamic Hypergraph-Based {KV} Cache Compression for Large Language Models},
  author    = {Zhang, Ziqiang and Qiu, Yugen and Liu, Hong and Cao, Liujuan},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
