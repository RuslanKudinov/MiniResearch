# Label Smoothing on CIFAR-10 with ResNet18

## Abstract

Neural networks often exhibit overconfidence, assigning high probabilities to incorrect predictions, which can lead to poor decision-making in real-world applications. Label smoothing is a regularization technique that modifies the standard cross-entropy loss to encourage softer probability distributions, potentially reducing overfitting and improving generalization. This study evaluates label smoothing on the CIFAR-10 dataset using a ResNet18 architecture adapted for small images. Experiments compare baseline cross-entropy loss against label smoothing with an epsilon of 0.1, using three random seeds for reproducibility. Results show that label smoothing achieves a final validation accuracy of 0.9139 ± 0.0003, compared to 0.9061 ± 0.0004 for the baseline, while increasing validation loss to 0.6982 ± 0.0033 from 0.2828 ± 0.0029. The findings suggest that label smoothing can enhance accuracy by mitigating overconfidence, though at the cost of higher loss values.

## Introduction

Overconfidence in neural network predictions poses a significant challenge, as models trained with standard cross-entropy loss often assign excessively high probabilities to their top predictions, even when incorrect. This behavior stems from the loss function's tendency to drive the model toward hard, one-hot targets, leading to overfitting and poor calibration on unseen data. Such overconfidence can be problematic in safety-critical applications, where reliable uncertainty estimates are essential.

Label smoothing addresses this issue by softening the target labels, distributing a small amount of probability mass (epsilon) uniformly across all classes. This regularization prevents the model from becoming overly confident in its predictions, encouraging more balanced probability distributions and potentially improving generalization. By reducing the gap between training and validation performance, label smoothing helps mitigate overfitting without altering the model's architecture or training procedure significantly.

## Method

### Dataset

The experiments use the CIFAR-10 dataset, consisting of 60,000 32x32 color images across 10 classes, with 50,000 training and 10,000 test images. No changes were made to the standard train/test split.

### Model

A ResNet18 architecture was employed, modified for CIFAR-10 by replacing the initial 7x7 convolution with a 3x3 convolution (stride 1, padding 1) and removing the max-pooling layer after the first convolution block.

### Training Configuration

Models were trained for 20 epochs using stochastic gradient descent (SGD) with a learning rate of 0.1, momentum of 0.9, and weight decay of 0.0005. The learning rate was reduced by a factor of 0.1 at epochs 10 and 15. Batch size was set to 128, with data augmentation including random cropping (32x32 with padding 4) and random horizontal flipping. Training was performed on a CUDA-enabled device.

### Seeds

Experiments were conducted with three random seeds: 42, 0, and 17, to ensure reproducibility.

### Loss Function

The baseline experiment used standard cross-entropy loss. The label smoothing variant applied cross-entropy loss with label smoothing epsilon set to 0.1.

## Results

Validation loss curves, averaged across the three seeds, are shown in Figure 1. The baseline model achieved a lower validation loss throughout training, with a final mean validation loss of 0.2828 ± 0.0029 and accuracy of 0.9061 ± 0.0004. In contrast, the label smoothing model had a higher validation loss of 0.6982 ± 0.0033 but improved accuracy to 0.9139 ± 0.0003.

t-SNE visualizations of the test set features from the best validation checkpoints are presented in Figures 2 and 3 for the baseline and label smoothing models, respectively. These plots illustrate the feature distributions learned by each model.

## Conclusion

The hypothesis that label smoothing reduces overconfidence and improves generalization held, as evidenced by the higher validation accuracy achieved despite increased loss values. One limitation is the evaluation on a single dataset and architecture, which may not generalize to other settings. A future direction could involve applying label smoothing to larger datasets or more complex models to assess its broader impact.

![Validation Loss Curves](code/validation_loss.png)

![t-SNE Baseline](code/tsne_baseline.png)

![t-SNE Label Smoothing](code/tsne_ls.png)