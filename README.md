<div align="center">

# 👀 GSLG-Net

### Semantic Distillation and Multi-Scale Anchor Regression for Robust Gaze Target Estimation

**AAAI 2027**

Kaidi Zhang · Changlong Jiang · Yang Xiao · Haohong Kuang · Hang Xu · Wenzheng Zeng · Ran Wang · Zhiguo Cao

[Method](#method) · [Results](#results) · [Supplementary figures](#supplement) · [Citation](#citation)

</div>

GSLG-Net predicts where a person is looking from an RGB image and their head bounding box. It combines person-conditioned semantic reasoning with coarse-to-fine anchor regression to improve localization across dataset shifts.

![GSLG-Net pipeline with global semantic reasoning, training-only textual supervision, and coarse-to-fine anchor regression](assets/pipeline.png)

<details>
<summary>Why evaluate both directions of cross-dataset transfer?</summary>

GazeFollow (GF) covers a wide range of scenes. VideoAttentionTarget (VAT) and ChildPlay (CP) concentrate on particular settings and interactions. Training on GF and training on a specialized dataset test different aspects of generalization. The paper evaluates all six directed transfers.

![Motivation for evaluating broad-source and specialized-source transfer](assets/motivation.png)

</details>

<a id="method"></a>

## 🧠 Method

1. **Person-conditioned visual encoding.** A frozen DINOv3 ViT-B/16 encodes the 448 × 448 scene. A head encoder processes a 128 × 128 crop. The head embedding and box coordinates form a gaze token that interacts with the image patches in a Transformer. Two learnable queries then attend to the refined patches to represent the person’s action and the scene context with nearby entities.
2. **Training-time semantic distillation.** Qwen3-VL generates separate action and scene descriptions from the scene image and the head box. Frozen LongCLIP encodes the two fields, and an InfoNCE objective aligns each visual query with its corresponding text embedding. At inference, the two semantic features come directly from the image and head box.
3. **Coarse-to-fine anchor regression.** A shared decoder processes 7 × 7, 14 × 14, and 28 × 28 anchor grids. At each scale, anchors attend to the visual semantic queries, exchange position-aware evidence, and sample scene features through deformable attention. Refined coarse features are spatially aligned and passed to the next grid. The final point is the weighted sum of offset-corrected anchor coordinates, with a softmax over all 1,029 anchors.

<a id="results"></a>

## 📊 Quantitative results

The camera-ready paper reports a **30.7%** lower Avg L₂ for **VAT → GF** and a **32.5%** lower Avg L₂ for **CP → GF** compared with the best reported baseline in each direction. The chart shows the localization error for all six source-only transfers.

![Camera-ready cross-dataset localization error for GSLG-Net and the lowest-error baseline in each of the six directions](assets/transfer-results.png)

<details>
<summary>Full GSLG-Net results from camera-ready Tables 1 and 2</summary>

| Source → Target | AUC ↑ | Avg L₂ / L₂ ↓ | Min L₂ ↓ | In-frame AP ↑ |
| --- | ---: | ---: | ---: | ---: |
| VAT → GF | 0.826 | 0.185 | 0.118 | — |
| CP → GF | 0.824 | 0.179 | 0.117 | — |
| CP → VAT | 0.871 | 0.158 | — | 0.703 |
| VAT → CP | 0.899 | 0.137 | — | 0.999 |
| GF → VAT | 0.934 | 0.096 | — | — |
| GF → CP | 0.927 | 0.111 | — | — |
| GF → GF | 0.919 | 0.091 | 0.046 | — |
| VAT → VAT | 0.933 | 0.097 | — | 0.905 |
| CP → CP | 0.928 | 0.103 | — | 0.999 |

Avg L₂ and Min L₂ are reported for GazeFollow. For VAT and CP, the table uses L₂ and reports in-frame AP where the training source provides in-frame supervision.

</details>

### 🔍 Qualitative comparisons

For each pair, GSLG-Net is on the left and Gaze-LLE is on the right. Red marks the prediction and green marks the ground truth.

![Qualitative gaze target comparisons across the four specialized-source transfer directions](assets/qualitative.png)

<a id="supplement"></a>

## 🧩 Supplementary figures

<details>
<summary>Semantic extractor, text generation, and anchor decoder</summary>

Panel (a) shows person-conditioned visual queries. Panel (b) illustrates training-time text generation. Panel (c) shows how the decoder passes spatially aligned features between anchor scales.

![Supplementary diagram of semantic extraction, structured text generation, and multi-scale anchor interaction](assets/technical-details.png)

</details>

<details>
<summary>Anchor confidence in ambiguous scenes</summary>

The five highest-confidence regressed anchors account for **66.20%** and **91.91%** of total confidence in the two illustrated examples. The rightmost panels show the corresponding human annotations.

![Supplementary visualization comparing broad anchor attention, clustered regressed anchors, and human annotations](assets/anchor-confidence.png)

</details>

## 📦 Release

The inference code, checkpoints, and generated text annotations are planned for a later release.

<a id="citation"></a>

## 📚 Citation

```bibtex
@inproceedings{zhang2027gslgnet,
  title     = {{GSLG-Net}: Semantic Distillation and Multi-Scale Anchor Regression for Robust Gaze Target Estimation},
  author    = {Zhang, Kaidi and Jiang, Changlong and Xiao, Yang and Kuang, Haohong and Xu, Hang and Zeng, Wenzheng and Wang, Ran and Cao, Zhiguo},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
