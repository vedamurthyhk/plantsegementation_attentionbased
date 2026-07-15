# plantsegementation_attentionbased
Improving Plant Disease Segmentation and Severity Estimation Using Attention-Guided U-Net and DeepLab Architectures.
## Results

Among the developed U-Net variants,the U-Net built with ResNet34 backbone showed best overall performance: 
98.82% accuracy, 88.91% mean IoU, and 79.34% BF1 score. 
For DeepLabV3 based models, the ResNet50-CBAM achieved best overall performance with 
98.73% accuracy, 68.65% mean IoU, and 64.67% BF1 score.

| Metric | Score |
|--------|-------|
| IoU | 97.69 % |
| Dice Score | 98.83 % |

Evaluated on the held-out test split (20 % of the dataset) at a classification threshold of 0.5.
