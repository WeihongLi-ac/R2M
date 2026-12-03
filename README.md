<div align="center">
<h2 align="center"><img src="figures/icon.png" alt="icon" width="28" style="vertical-align: middle;">&nbsp; Rotate to Merge: Uncovering and Resolving Subspace Conflicts<br>in Model Merging</h2>

Xiaorui Zhao<sup>1</sup>, [Jian-Fang Hu](https://www.isee-ai.cn/~hujianfang/)<sup>1,†</sup>, [Wei-Hong Li](https://weihonglee.github.io/)<sup>2,†</sup>

<sup>1</sup>Sun Yat-sen University &nbsp;&nbsp; <sup>2</sup>University of Bristol &nbsp;&nbsp; <sup>†</sup>Co-corresponding authors

<img src="https://img.shields.io/badge/arXiv-coming%20soon-b31b1b" alt="arXiv">
</div>

<p align="center">
  <img src="figures/teaser.png" width="95%" alt="Standard model merging versus Rotate to Merge (R2M)"/>
</p>
<p align="justify">
  <em><b>Standard model merging versus our Rotate to Merge (R2M).</b> Nonnegative global alignment on complete task vectors (a) can hide conflicting interactions between components (c), because reinforcing (red) and conflicting (blue) contributions cancel out under singular-value-weighted aggregation. These conflicts can remain after whole-update alignment or component rescaling (b). R2M jointly optimizes orthogonal rotations of singular directions to reduce conflicts while preserving within-task orthonormality (d).</em>
</p>

## Updates
* Dec 2026: Repository created. Code is coming soon.

## Overview
<p align="justify">
  Model merging integrates task-specific models by combining their parameter updates, but cross-task interference can degrade the merged model. Alignment between complete task vectors provides only an aggregate measure of compatibility: positive and negative interactions between individual singular components can offset one another, concealing local conflicts even when overall alignment is favorable.
</p>
<p align="justify">
  We propose <b>Rotate to Merge (R2M)</b>, which mitigates these conflicts by coordinating interactions between singular components before merging. R2M jointly learns orthogonal rotations of the left and right singular vectors under a singular-value-weighted alignment objective, which explicitly encourages pairwise directional agreement on both the input and output sides, with component magnitudes determining the contribution of each interaction. The rotations are optimized on the orthogonal manifold, maintaining within-task orthonormality throughout optimization. We further introduce energy-aware aggregation to balance task contributions by reducing the relative influence of high-magnitude updates.
</p>

<p align="center">
  <img src="figures/results.png" width="95%" alt="Comparison of global alignment and R2M"/>
</p>
<p align="justify">
  <em>Pairwise interactions between the output singular directions of OCRVQA and Flickr30k LoRA task vectors (LLaVA, layer-0 <code>v_proj</code>): (a) before alignment, (b) after global alignment of the complete task vectors, and (c) after applying R2M. Negative similarities persist after global alignment, whereas R2M reduces directional opposition, particularly among the leading components (black boxes).</em>
</p>

<p align="justify">
  R2M achieves new state-of-the-art results on two benchmarks: multimodal generative model merging on MM-MergeBench (LLaVA), and vision model merging on the 8-, 12- and 16-task CLIP benchmarks (ViT-B/32, ViT-B/16, ViT-L/14). Both use the LoRA setting.
</p>

## Code
Code and instructions will be released soon.

## Contact
For any questions, please contact Xiaorui Zhao, [Jian-Fang Hu](https://www.isee-ai.cn/~hujianfang/) or [Wei-Hong Li](https://weihonglee.github.io/).

## Acknowledgements
We thank the authors of [RobustMerge](https://github.com/AuroraZengfh/RobustMerge) and [DC-Merge](https://github.com/Tobeginwith/DC-Merge) for their source code.

## Citation
```bibtex
@article{zhao2026r2m,
  title={Rotate to Merge: Uncovering and Resolving Subspace Conflicts in Model Merging},
  author={Xiaorui Zhao and Jian-Fang Hu and Wei-Hong Li},
  year={2026}
}
```
