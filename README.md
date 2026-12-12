# GSLG-Net

**Semantic Distillation and Multi-Scale Anchor Regression for Robust Gaze Target Estimation**

AAAI 2027 · Kaidi Zhang, Changlong Jiang, Yang Xiao, Haohong Kuang, Hang Xu, Wenzheng Zeng, Ran Wang, Zhiguo Cao

GSLG-Net predicts where a person is looking from an RGB image and their head bounding box. It is designed for gaze target estimation across datasets with different scenes and interaction patterns.

![Motivation for GSLG-Net and its global semantic and local regression modules](assets/motivation.png)

## Method

During training, a vision-language model describes the target person's action and the surrounding scene. The model distills these descriptions into two visual queries. At inference, the scene image and head box provide all inputs. The visual queries guide a coarse-to-fine decoder that predicts an offset and confidence for each anchor and combines them into a single gaze point.

![GSLG-Net pipeline showing training-only semantic distillation and multi-scale anchor regression](assets/pipeline.png)

## Paper results

The paper evaluates six directed transfers and three within-dataset settings across **GazeFollow**, **VideoAttentionTarget**, and **ChildPlay**. The reported average normalized gaze distance on GazeFollow is **0.185** when training on VideoAttentionTarget and **0.179** when training on ChildPlay.

The inference code, checkpoints, and generated text annotations are planned for a later release.

## Citation

```bibtex
@inproceedings{zhang2027gslgnet,
  title     = {{GSLG-Net}: Semantic Distillation and Multi-Scale Anchor Regression for Robust Gaze Target Estimation},
  author    = {Zhang, Kaidi and Jiang, Changlong and Xiao, Yang and Kuang, Haohong and Xu, Hang and Zeng, Wenzheng and Wang, Ran and Cao, Zhiguo},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
