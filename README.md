# SIEVE: Preserving Cross-Image Evidence via Depth-Aware Token Compression
<div>
  <a href="https://nitishshukla86.github.io/">Nitish Shukla</a><sup>1</sup>&emsp;
  <a href="https://surgan12.github.io/">Surgan Jandial*</a><sup>2</sup>&emsp;
  <a href="https://tanbuinhat.github.io/">Nhat-Tan Bui*</a><sup>3</sup>&emsp;
  <a href="https://engineering.msu.edu/directory/faculty/rossarun">Arun Ross</a><sup>1</sup>
</div>
<div>
    <sup><b>1</b></sup> Michigan State University&emsp; <sup><b>2</b></sup> DatologyAI&emsp; <sup><b>3</b></sup> Carnegie Mellon University<br>
</div>

<!-- SIEVE is a training-free method that compresses the visual tokens of a multi-image prompt to a fixed
budget. It pools each image before the decoder, then reduces the tokens in attention-scored stages
inside the decoder, giving every image an equal share and merging each removed token into its most
similar survivor from the same image. The number of stages follows the image count,
S(N) = clip(N, 2, 4), and a closed-form schedule makes the depth-averaged token count meet the budget. -->

[![Paper](https://img.shields.io/badge/Paper-arXiv%202611.00351-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.00351)
[![Project page](https://img.shields.io/badge/Project-Page-2a78d6?logo=githubpages&logoColor=white)](https://nitishshukla86.github.io/SIEVE/)

<img src="figures/teaser.png" width="100%">

**Overview of SIEVE.**(a, upper)** Attention to queried objects (solid) versus same-area central boxes (dotted) on COCO~\cite{Lin_2014}; query-relevant attention concentrates in later decoder layers across backbones.
**(a, lower)** Queried-image share of global top-$10\%$ tokens (solid) and cross-question overlap (dashed) across decoder depth, motivating per-image allocation and deferred selection.
**(b)** Component contributions at a $6.25\%$ budget, averaged over five benchmarks; progressive merging adds $2.27$ points.
**(c)** At a $12.5\%$ budget, \method leads on five multi-image benchmarks.
**(d)** \method progressively selects equal per-image quotas and merges discarded tokens within each image. Colors denote the absorbing tokens.

<details>
<summary>Click here to read <strong>Abstract 📝</strong> ↘</summary>
Multi-image vision-language models (VLMs) incur substantial computational costs when processing long visual sequences. Compressing these sequences must preserve complementary evidence across images and keep tokens from different images separate. Global selection can underrepresent question-relevant images, and pruning in early decoder layers risks removing relevant content before sufficient multimodal processing, yet existing methods spend most of the budget on these early layers. We propose SIEVE, a training-free, single-pass framework that jointly allocates visual tokens across images and decoder depth. SIEVE first pools each image
into a compact spatial grid to reduce early processing cost. It then progressively selects representatives using prompt attention under equal per-image quotas and
aggregates unselected tokens into similar representatives from the same image. These operations keep every image represented and its tokens separate from other images,
while refining the retained representations. A closed-form schedule sets retention counts to target a prescribed average token budget across decoder layers. Across four backbones, SIEVE achieves the highest average performance at a 6.25% budget across five multi-image, four single-image, two video, and five embodied application benchmarks. On LLaVA-OneVision-7B, it outperforms the strongest baseline by 9.96 and 9.37 points at 6.25% and 12.5% budgets.

</details>

<!-- | | |
|---|---|
| **Retained visual tokens at each merging stage**, LLaVA-OneVision-7B at 6.25%. Darkened cells are no longer separate tokens. Reduction happens after layers 2, 19, 23 for the three-image question and 2, 21 for the two-image one. Red rings mark the object each question names (discount and cereal box). | **Accuracy vs. compute** on LLaVA-OneVision at B ∈ {1/16, 1/8, 1/4} (five-benchmark average). SIEVE has the highest accuracy at every compute level and, at B ≥ 1/8, exceeds the uncompressed model (dashed, 63.12). x-axis: estimated visual-token prefill TFLOPs. |
| <img src="figures/qualitative.png" width="100%"> | <img src="figures/flops.png" width="100%"> | -->

## Code

The code will be released soon.

## Citation

```bibtex
@article{shukla2026sieve,
  title   = {{SIEVE}: Preserving Cross-Image Evidence via Depth-Aware Token Compression},
  author  = {Shukla, Nitish and Jandial, Surgan and Bui, Nhat-Tan and Ross, Arun},
  journal = {arXiv preprint arXiv:2611.00351},
  year    = {2026}
}
```
