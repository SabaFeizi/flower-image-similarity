# Technical Report: Flower Image Similarity with Center Loss

## Objective

Given two independent flower photographs, estimate whether they belong to the same Oxford Flowers 102 category. The primary metric is pair-level ROC AUC on held-out images.

## Data and method

We use the official 1,020 training images, 1,020 validation images, and 6,149 test images. The splits share 102 species. Each diagnostic split uses 4,000 same-species and 4,000 different-species pairs, and the test uses 5,000 of each. Pairs are seeded, unordered, distinct within each split, and shared across models.

ImageNet-pretrained ResNet encoders produce 128-dimensional embeddings through a learned projection. Training uses cross-entropy, optionally augmented by center loss with weight 0.1. Center loss penalizes squared Euclidean distance to the learned species center. We train for 10 epochs with AdamW, seed 42, batch size 64, and learning rates of 0.0001 for the encoder and 0.001 for the projection and classifier. Pair scores are cosine similarities between normalized embeddings.

Part 1 evaluates the two ResNet-18 configurations at the final epoch. Part 2 compares three configurations using the checkpoint with the highest validation ROC AUC in epochs 1–10. All three selected epoch 10. The final model was selected by validation ROC AUC before test evaluation.

## Results

| Configuration | Train AUC | Validation AUC | Test AUC | Test AP | Test TPR at FPR ≤ 1% |
| --- | ---: | ---: | ---: | ---: | ---: |
| ResNet-18, cross-entropy | 0.9992 | 0.9803 | 0.9813 | 0.9812 | 71.34% |
| ResNet-18, cross-entropy + center loss | 1.0000 | 0.9882 | 0.9888 | 0.9890 | 81.30% |
| ResNet-50, cross-entropy + center loss | 1.0000 | 0.9943 | 0.9958 | 0.9960 | 92.82% |

Adding center loss to ResNet-18 increased test ROC AUC by approximately 0.75 percentage points and low-FPR TPR by 9.96 points. The ResNet-50 configuration added approximately 0.69 test AUC points using unrounded scores and 11.52 low-FPR TPR points over ResNet-18 with center loss. That comparison changes both backbone and pretrained weights.

## Fit diagnosis

Validation AUC improved through epoch 10 in all three configurations. The extended runs ended with train–validation AUC gaps of 0.0189, 0.0118, and 0.0057, respectively. Training AUC was near saturation while validation performance continued to improve. The observed curves show a generalization gap but no clear validation deterioration or evidence of underfitting in this run.

## Limitations

This is a fixed-seed, within-species evaluation. Results may vary across seeds and unknown flower species. Test pairs can share images, so pair-level observations are dependent. Average precision reflects the balanced evaluation sample, and the reported low-FPR TPR is read from the test ROC. A deployment threshold requires separate calibration.

## References

- [Oxford Flowers 102 dataset](https://www.robots.ox.ac.uk/~vgg/data/flowers/102/)
- [Nilsback and Zisserman, Automated Flower Classification over a Large Number of Classes](https://www.robots.ox.ac.uk/~men/papers/nilsback_icvgip08.pdf)
- [Wen et al., A Discriminative Feature Learning Approach for Deep Face Recognition](https://ydwen.github.io/papers/WenECCV16.pdf)
- [He et al., Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385)
- [Musgrave et al., A Metric Learning Reality Check](https://arxiv.org/abs/2003.08505)
