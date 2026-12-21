---
layout: post
title: "Lee and Park (2020) CenterMask"
date: 2026-12-17
category: paper
tags: code
bibtex:
  type: inproceedings
  title: "CenterMask: Real-Time Anchor-Free Instance Segmentation"
  author: "Youngwan Lee and Jongyoul Park"
  booktitle: "Proc. CVPR"
  year: 2020
  arxiv: 1911.06667
  github: https://github.com/youngwanLEE/centermask2
---

This paper introduces CenterMask model for instance segmentation. It is built on the [FCOS](/2025-07-08-tsch19-fcos) object detector. It is a anchor-free one-stage model that detects objects first, then applies a spatial attention-guided mask head to the detected regions to produce pixel masks. It also introduces VoVNetV2, a backbone that combines one-shot feature aggregation, residual connections, and channel attention. The lightweight version, CenterMask-Lite, reduces feature widths, head depths, and input resolution to improve inference speed.

## Comparison with other segmentation models

Instance segmentation predicts a category, a bounding box, and a separate pixel mask for each object.

[Mask R-CNN](https://arxiv.org/abs/1703.06870) starts with a feature proposal network (FPN) to generate feature maps. Then uses a region proposal network (RPN) that runs over each predefined anchors to predict an objectness score and the box offsets. This followed by a filtering step with NMS to produce a set of region proposals. Then RoIAlign is applied to sample the feature maps at each region proposal to produce a fixed-size feature tensor. These tensors are feed into the prediction head (the second stage) to classify objects, refine the boxes, and predict masks. The second stage can predict better because it has extra information (the fixed-size feature tensor) that is more object-aligned.

[YOLACT](https://arxiv.org/abs/1904.02689) is a one-stage model because it does not need to generate region proposals before prediction head. Its ProtoNet branch produces prototype masks from the FPN. And the prediction head uses the features from FPN directly to classify objects, box offsets, and mask coefficients at each anchor location, which the NMS is applied to the output of this prediction head.

CenterMask is another one-stage model. Its FPN produces feature maps for the [FCOS detector](https://arxiv.org/abs/1904.01355) to predict classes, centerness score, and boxes at each spatial location and scale. These dense predictions are then filtered by a score threshold and NMS. Then it uses a *spatial attention-guided mask* (SAG-Mask) branch to process each *RoIAlign-pooled surviving region* with convolutions to produce mask logits.

![](/img/centermask.png)

Technically, CenterMask is a two-step pipeline on a one-stage detector. The FCOS detects objects (classes and boxes) and the mask head must wait for the boxes to predict the masks. Unlike Mask R-CNN, localization (box regression) is performed only once.

## Components

The inference pipeline of the CenterMask model is as follows:

![](/img/centermask-pipeline.png)

The backbone network is a ResNet-101 or VoVNetV2-based network. As in FCOS, backbone features C3 to C5 are used to create features P3 to P7 in the FPN.

Then FCOS head applies to each level of features to predict the classes, boxes, and centerness. Then score filtering and NMS are applied to the predictions to shortlist the proposals, and adaptive pyramid assignment selects the corresponding feature map for each proposal.

Adaptive pyramid assignment selects the corresponding feature map for each proposal. It picks the one with the best fit feature for the mask. FCOS detection predicts the box boundaries only, which may use a different feature map than what the mask would need. A particular design is that FCOS box detection uses P3 to P7 but pyramid assignment will assign a box to only P3 to P5 for use in the following RoIAlign step.

Afterwards, the box proposals will be used to crop the feature maps to produce fixed-size ($14\times14\times C$, with $C=256$ in the reference implementation) feature tensors using RoIAlign. Then these tensors are processed by the SAG-Mask head to produce $28\times28\times K$ mask logits for $K$ categories.

The MaskIoU head is an optional branch that predicts the mask IoU as the mask quality estimate. It helps to recalibrate the detection score used to rank masks.

The strides of the feature maps in the feature pyramid are as follows:

| Level | Nominal stride | For box detection | For mask |
| ----- | -------------- | ----------------- | -------- |
| P3 | 8 | Yes | Yes |
| P4 | 16 | Yes | Yes |
| P5 | 32 | Yes | Yes |
| P6 | 64 | Yes | No |
| P7 | 128 | Yes | No |

The paper proposed two versions (standard and lite) of CenterMask, both of the same architecture but different design parameters:

| Component | Standard CenterMask | CenterMask-Lite |
| --------- | ------------------- | --------------- |
| FPN width | 256 channels | 128 channels |
| Convolutions per FCOS tower | 4 | 2 |
| Mask feature convolutions | 4 | 2 |
| Mask feature width | 256 channels | 128 channels |
| Test image short side | 800 pixels | 600 pixels |

A smaller model makes the model run faster at the cost of lower accuracy. As in FCOS, the convolution tower toward classification is not shared with the tower toward box regression and centerness. The FCOS head is shared across all pyramid levels, but there is a learned scale for each level's box distances.

## FCOS Head for Box Detection

The backbone and FPN produces feature maps P3 to P7 eactly as in many other models: C5 from backbone produces P5 by a 1x1 convolution, then P3 and P4 are produced by a 1x1 convolution of C3 and C4 and added with a 2x upsampled version of P4 and P5 respectively. In CenterMask, the upsampling is using `F.interpolate(mode="nearest")`. Then P6 and P7 are produced by a stride-2 3x3 convolution of P5 and P6 respectively.

FCOS is a fully convolutional detector. There are two convolution towers of 3x3 conv+GroupNorm+ReLU in the FCOS head, for category classification and box regression/centerness respectively. Then three 3x3 conv of different number output channels served as the predictors: a $C$ channel conv to predict class score logits, a 1 channel conv to predict centerness score, and a 4 channel conv+ReLU to predict box regression (left, top, right, bottom offsets).

The FCOS head is shared by all pyramid levels, even each level has a different stride. Each spatial location in the feature map has a nominal "center coordinate" $(x,y)$, i.e., for a feature map of stride $s$, the row $i$ and column $j$ (zero-based) location is:

$$
\begin{aligned}
x &= (j+0.5)s, \\
y &= (i+0.5)s.
\end{aligned}
$$

The box regression is to predict the bounding box for the object approximately centered at $(x,y)$, which expects the coordinates for left, top, right, and bottom edges are:

$$
\begin{aligned}
x_1 &= x - \ell, \\
y_1 &= y - t, \\
x_2 &= x + r, \\
y_2 &= y + b,
\end{aligned}
$$

Hence the box regression results must be positive. Since the same FCOS head is used for different feature level, a *learned scale factor* is used in FCOS to multiply to the predicted $(\ell,t,r,b)$ offsets depends on the feature level used. Original implementation uses $\exp(z)$ to enforce positivity. The later implementation uses ReLU.

The same object on the image may be predicted at multiple locations. To help prediction and training, FCOS predicts a *centerness score*, whose training target is:

$$
c^\ast=\sqrt{
\frac{\min(l,r)}{\max(l,r)}
\frac{\min(t,b)}{\max(t,b)}
}.
$$

This value is 1 at the box center and decreases toward its boundaries. This is independent of the scale factor used. The model computes the final class score as the multiplication of class logits and the centerness score. The final class score is used for ranking and in NMS.

## Adaptive Pyramid Assignment

FCOS predicts a box for each location in the feature map. There are a lot of overlapping boxes. Applying threshold to the class score and run non-maximum suppression (NMS), only few box proposals survived.

A box proposal encloses an object. A mask will be predicted in this box. To predict the mask, feature needs to be extracted from the feature map using RoIAlign. CenterMask uses only features from P3 to P5 for RoIAlign. An assignment algorithm is used to select the corresponding feature map for each box proposal before RoIAlign.

The level selected is based on the box's area $A_\text{RoI}$ relative to the input image area $A_\text{image}$:

$$
k=\operatorname{clamp}\left(
  \left\lceil k_{\max}-\log_2\frac{A_{\text{image}}}{A_{\text{RoI}}}\right\rceil,
  k_{\min},
  k_{\max}
\right).
$$

Since P3 to P5 are used, $k_{\min}=3$ and $k_{\max}=5$. The selection depends on relative area, hence robust to image resizing. A small box will use P3 features and a large box will use P5 features.

Once the pyramid level is selected, RoIAlign is applied to the feature map to produce a $14\times14$ feature tensor.

## Spatial Attention-Guided Masks

The spatial attention-guided mask (SAG-mask) head is a purely convolutional network that predicts the pixel masks for each instance. Its input is a $14\times 14\times C$ tensor produced by RoIAlign.

In the SAG-mask branch, the input tensor is first processed by four 3x3 conv+ReLU. Then the spatial attention module (SAM) is applied. Let the input tensor to SAM be $X$,

$$
\begin{aligned}
X &\in \mathbb{R}^{C\times14\times14} \\
P_\text{avg} &= \operatorname{avgpool}_c(X)  && \in \mathbb{R}^{1\times14\times14} \\
P_\text{max} &= \operatorname{maxpool}_c(X)  && \in \mathbb{R}^{1\times14\times14} \\
A &= \sigma(\operatorname{Conv}_{3\times3}(\operatorname{concat}(P_\text{avg},P_\text{max}))) && \in \mathbb{R}^{1\times14\times14} \\
Y &= X \odot A  && \in \mathbb{R}^{C\times14\times14}
\end{aligned}
$$

The tensor $A$ is the "attention map" that is *broadcast* across channels. It changes the strength of features at each position without changing the tensor's shape. Its purpose is to select useful positions in the crop for mask prediction.

After the pointwise multiplication, a $2\times2$ transposed convolution+ReLU upsamples the attended features to $28\times28$. Then a final $1\times1$ convolution predicts class-specific mask logits. The mask logits have $K$ channels, one for each category. This is a convenience in the model design since each category should generate masks differently. The channel corresponding to the category predicted by the FCOS head will be extracted to create the mask.

## VoVNetV2 Backbone

The CenterMask paper also proposed to use VoVNetV2 to replace ResNet as the backbone.

VoVNet uses *one-shot aggregation* (OSA). Several convolution layers run sequentially, then the input and intermediate outputs are concatenated once and fused by a $1\times1$ convolution:

$$
Y = \operatorname{Conv}_{1\times1}(\operatorname{concat}(X_0,X_1,\ldots,X_n))
$$

This fused output exposes the features with different processing depths. 
VoVNetV2 also adds an identity connection to compatible blocks and *effective squeeze-and-excitation* (eSE) channel attention:

$$
g=\operatorname{HardSigmoid}(W\operatorname{GAP}(Z)+b),\qquad
Y=X_0+g\odot Z.
$$

Hard sigmoid function is a piecewise linear approximation of the sigmoid function. It still preserves sigmoid's $[-1,1]$ range. The global average pooling (GAP) produces one descriptor per channel. The channel weight $g$ ("gates") scales tensor $Z$ and then adds to the input $X_0$ of the OSA block to produce the output $Y$.

Squeeze-and-excitation (SE) as in MobileOne network uses two convolutions to project the channel. Here a gate rescales the channel, hence called *effective* SE. It selects the effective channels throughout the backbone.

The identity addition applies when input and output dimensions match. The first block of a stage can change channel width without this addition. Global average pooling produces one descriptor per channel, and a channel-preserving projection predicts the gates. Conventional SE instead reduces and restores the channel dimension through two projections.

## Training

CenterMask was trained on COCO dataset. The training requires a category, a bounding box, and an individual mask for every annotated instance. A training iteration proceeds as follows:

1. Resize and transform the image, boxes, and masks consistently.
2. Compute backbone, FPN, and dense FCOS outputs.
3. Assign feature locations based on groundtruth boxes.
4. Decode candidate boxes, filter them, and apply NMS.
5. Match regions to groundtruth instances and extract mask features with adaptive RoIAlign.
6. Crop and resize the matched instance masks to form mask targets.
7. Calculate classification, centerness, box regression, mask, and mask IoU losses.

Assume the MaskIoU branch enabled, CenterMask training minimizes five loss terms:

$$
L=
L_{\text{cls}}
+L_{\text{box}}
+L_{\text{center}}
+L_{\text{mask}}
+\lambda_{\text{quality}}L_{\text{quality}}
$$

Where $\lambda_{\text{quality}}=1$ in the reference implementation. 
Each term has its own normalization, so each loss may not have equal contributions. The loss metric has two parts: detection (dense FCOS locations) and segmentation (matching selected regions to groundtruth instances).

### Detection losses from FCOS branch

$L_\text{cls}$ is the classification loss. It is defined as the sigmoid [focal loss](https://arxiv.org/abs/1708.02002):

$$
\begin{aligned}
p_{ic} &= \sigma(s_{ic}), \\
L_\text{cls} &= \operatorname{FL}(p,y) = -\alpha y(1-p)^\gamma\log p - (1-\alpha)(1-y)p^\gamma\log(1-p).
\end{aligned}
$$

where $s_{ic}$ is the predicted class score (logit) of category $c$ at location $i$, so $p_{ic}$ is the predicted probability. The corresponding target probability is $y_{ic}$, which is 1 for the assigned groundtruth category and 0 otherwise. A background location has zeros for every foreground category.

Hyperparameters $\alpha$ and $\gamma$ control the balance between easy and hard examples. Focusing parameter $\gamma$ typically between 0 and 5, the larger the less important are the loss contributed by high-confidence predictions. Balancing factor $\alpha$ typically between 0 and 1. It is a weight to the rare positive classes, contrasting the abundant negative background classes. The default values are $\alpha=0.25$ and $\gamma=2$.

$L_\text{cls}$ sums over locations and categories, then divides by $N_\text{pos}+B$, where $N_\text{pos}$ is the number of foreground locations and $B$ is the number of images in the training batch.

$L_\text{box}$ is the box regression loss. For a foreground location $(x,y)$ assigned to groundtruth box $(x_1^\ast,y_1^\ast,x_2^\ast,y_2^\ast)$, the distance targets are

$$
B^\ast = (l^\ast,t^\ast,r^\ast,b^\ast)
=
(x-x_1^\ast,\,y-y_1^\ast,\,x_2^\ast-x,\,y_2^\ast-y).
$$

Let the predicted box be $B = (l,t,r,b)$, in the same coordinate system as the groundtruth box. The box regression loss uses [GIoU loss](https://arxiv.org/abs/1911.08287):

$$
\begin{aligned}
\operatorname{GIoU}(B,B^\ast) &= \operatorname{IoU}(B,B^\ast) - \frac{|C|-|B\cup B^\ast|}{|C|} \\
L_\text{box} &= \frac
    {\sum_{i\in\mathcal P}c_i^\ast \left[1-\operatorname{GIoU}(B_i,B_i^\ast)\right]}
    {\sum_{i\in\mathcal P}c_i^\ast}.
\end{aligned}
$$

where $C$ is the smallest enclosing rectangle of $B$ and $B^\ast$, $c_i^\ast$ is the target centerness for location $i$, and $\mathcal P$ is the set of foreground locations. This makes the locations near the groundtruth center contribute more (hence those locations receive more supervision to predict the box).

$L_\text{center}$ is the centerness loss. For a groundtruth centerness $c_i^\ast$ and predicted centerness $\hat c_i$, the loss is the average binary cross-entropy over foreground locations:

$$
\begin{aligned}
c_i^\ast &= \sqrt{
    \frac{\min(l_i^\ast,r_i^\ast)}{\max(l_i^\ast,r_i^\ast)}
    \frac{\min(t_i^\ast,b_i^\ast)}{\max(t_i^\ast,b_i^\ast)}
} \in [0,1] \\
L_\text{center} &= -\frac{1}{|\mathcal P|}
   \sum_{i\in\mathcal P} \Big[c_i^\ast\log\hat c_i +(1-c_i^\ast)\log(1-\hat c_i) \Big].
\end{aligned}
$$

Note that the detection loss uses foreground locations, not the number of groundtruth objects. Each groundtruth object can be assigned to multiple feature map locations as long as $\min(l^\ast,t^\ast,r^\ast,b^\ast) \ge 0$ at that location. There is also a *maximum groundtruth distance* defined as $d_{\max} = \max(l^\ast,t^\ast,r^\ast,b^\ast)$, which must be below some threshold (1.5x the stride) depending on the feature level.

### Segmentation losses from SAG-Mask branch

$L_\text{mask}$ is the mask loss. Each foreground region is matched to its groundtruth instance. The groundtruth mask is cropped to the region and resized to $28\times28$. Then the mask channel for the groundtruth category is selected, and the mask loss is the average binary cross-entropy over the region:

$$
\begin{aligned}
L_\text{mask} &= -\frac{1}{|\mathcal R_+| 28^2}
   \sum_{r\in\mathcal R_+}\sum_{u,v}
   \Big[Y_{ruv}\log P_{ruv} +(1-Y_{ruv})\log(1-P_{ruv}) \Big].
\end{aligned}
$$

here, $\mathcal R_+$ is the set of foreground-matched regions, $Y_{ruv}$ is the groundtruth mask pixel value at location $(u,v)$ in the region $r$, and $P_{ruv}$ is the predicted mask pixel value at the same location.

Foreground region is a candidate box that overlaps a groundtruth object sufficiently. For a box $R$, it is matched to a groundtruth box with highest IoU, and it is considered foreground if this IoU is also above 0.5. Multiple boxes survived NMS can be assigned to the same groundtruth box, hence $\vert\mathcal R_+\vert$ can be larger than the number of groundtruth objects.

In computing $L_\text{mask}$, the groundtruth mask is resized to $28\times28$, and then binarized and cropped to the foreground region (predicted box). If the predicted box includes extra background, this inaccuracy is not penalized by $L_\text{mask}$, but accounted for in the MaskIoU loss.

During training, two additional tweaks on the mask loss:

1. The groundtruth box is appended to the proposal box survived NMS as the input to the mask branch. This guarantees good boxes are used. It helps training the mask branch while the FCOS head is not producing accurate boxes
2. Proposals may be a lot and may match foreground and background regions. The list of boxes to the mask branch will be sampled to reduce the computation cost. Only a maximum number (512) of proposals are selected and it prioritized the foreground regions until it meets the target ratio (0.25). But then the background regions are discarded. Thus the maximum number of proposals per image processed by the mask branch is $512\times0.25=128$.

$L_\text{quality}$ is the MaskIoU loss. It depends on the current mask prediction (thresholded at 0.5) and its matched groundtruth mask:

$$
\begin{aligned}
\rho_r &= \frac{|G_r \cap R_r|}{|G_r|} \\
q_r^\ast &= \frac{\sum_{u,v}\bar P_{ruv}Y_{ruv}}
  {\sum_{u,v}\bar P_{ruv} +\left(\sum_{u,v}Y_{ruv}\right)/\rho_r -\sum_{u,v}\bar P_{ruv}Y_{ruv}} \\
  &= \frac{I_r}{A_r + A_r^\ast - I_r} \\
L_\text{quality} &= \frac{1}{2|\mathcal Q|} \sum_{r\in\mathcal Q} (\hat q_r - q_r^\ast)^2
\end{aligned}
$$

where $Y_r$ is the resized groundtruth mask, $\bar P_r$ is the predicted mask (binarized at threshold 0.5), $\hat q_r$ is the predicted mask IoU, and $\mathcal Q$ is the set of foreground-matched regions with positive target mask IoU.

The quantity $\rho_r$ is the ratio of groundtruth mask area $G_r$ that is inside the proposed region $R_r$ before resizing. $A_r^\ast \approx \sum_{u,v} Y_{ruv} / \rho_r$ is the full object area in the resized mask's coordinate scale (since the resizing preserves aspect ratio). Correspondingly, $A_r$ is the predicted mask area and $I_r$ is the intersection area of the predicted mask and the groundtruth mask, both in the resized mask's coordinate scale.

$L_\text{quality}$ supervises $\hat q_r$, the self-estimated mask IoU, while $L_\text{mask}$ supervises mask pixel predictions $P_{ruv}$.

At inference, the object classification score $s_\text{pred}$ produced by the FCOS head will be multiplied by the predicted mask IoU $\hat q_r$ to produce the final object score $s_\text{final}$:

$$
s_\text{final} = s_\text{pred} \hat q_r.
$$

A confident category prediction does not necessarily imply an accurate silhouette. This score is used for NMS and object selection to improve the mask AP.

### Training Schedule

| Setting | ResNet-50 1x | VoVNetV2-39 3x |
| ------- | ------------ | -------------- |
| Backbone initialization | ImageNet pretrained | ImageNet pretrained |
| Global batch size | 16 | 16 |
| Solver | SGD | SGD |
| Momentum | 0.9 | 0.9 |
| Weight decay | $10^{-4}$ | $10^{-4}$ |
| Initial learning rate | 0.01 | 0.01 |
| Iterations | 90,000 | 270,000 |
| Warm-up iterations | 500 at 1/3 LR | 500 at 1/3 LR |
| LR drops, each by 10 | 60,000 and 80,000 | 210,000 and 250,000 |
| Training short side | 800 | Randomly sampled from 640 to 800 |
| Maximum long side | 1333 | 1333 |
| Evaluation short side | 800 | 800 |

These values come from the [`centermask_R_50_FPN_1x.yaml`](https://github.com/youngwanLEE/CenterMask/blob/master/configs/centermask/centermask_R_50_FPN_1x.yaml) and [`centermask_V_39_eSE_FPN_ms_3x.yaml`](https://github.com/youngwanLEE/CenterMask/blob/master/configs/centermask/centermask_V_39_eSE_FPN_ms_3x.yaml) configurations. The training uses COCO 2017 dataset.

## Evaluation

This is the result from page 8, Table 5 of the [paper](https://arxiv.org/pdf/1911.06667), evaluated on COCO 2017 test set.

| Model | Backbone | Epochs | Mask AP | Box AP | FPS | GPU |
| ----- | -------- | ------ | ------- | ------ | --- | --- |
| Mask R-CNN | ResNet-101-FPN | 24 | 37.9 | 42.2 | 10.6 | V100 |
| CenterMask | ResNet-101-FPN | 24 | 38.3 | 43.1 | 13.9 | V100 |
| CenterMask | VoVNetV2-99-FPN | 36 | 40.6 | 45.8 | 11.9 | V100 |
| YOLACT-550 | ResNet-50-FPN | 48 | 28.2 | 30.3 | 43.5 | Titan Xp |
| CenterMask-Lite | VoVNetV2-19-FPN | 48 | 32.4 | 35.9 | 43.5 | Titan Xp |
| CenterMask-Lite | VoVNetV2-39-FPN | 48 | 36.3 | 40.7 | 35.7 | Titan Xp |

The APs are using IoU thresholds $0.50,0.55,\ldots,0.95$.

All of adaptive assignment, spatial attention, and mask scoring contribute comparable improvements to the mask AP. But the model does not outperform Mask R-CNN on small objects, due to the use of finer P2 mask features in Mask R-CNN.

## PyTorch Implementation

The signature component of CenterMask is the SAG-Mask branch. It is a fully convolutional network that predicts a binary mask for each foreground region:

```python
from torchvision.ops import roi_align

@dataclass(frozen=True)
class CenterMaskConfig:
    num_classes: int = 80
    channels: int = 256
    mask_convs: int = 4
    pool_size: int = 14
    min_level: int = 3
    max_level: int = 5
    sampling_ratio: int = 2

class SpatialAttention(nn.Module):
    def __init__(self):
        super().__init__()
        self.conv = nn.Conv2d(2, 1, 3, padding=1, bias=False)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        average = x.mean(dim=1, keepdim=True)
        maximum = x.amax(dim=1, keepdim=True)
        gate = self.conv(torch.cat((average, maximum), dim=1)).sigmoid()
        return x * gate

class SAGMaskHead(nn.Module):
    def __init__(self, config: CenterMaskConfig):
        super().__init__()
        layers = []
        for _ in range(config.mask_convs):
            layers.extend([
                nn.Conv2d(config.channels, config.channels, 3, padding=1),
                nn.ReLU(inplace=True),
            ])
        self.features = nn.Sequential(*layers)
        self.attention = SpatialAttention()
        self.upsample = nn.ConvTranspose2d(config.channels, config.channels, 2, 2)
        self.predict = nn.Conv2d(config.channels, config.num_classes, 1)

    def forward(self, pooled: torch.Tensor) -> torch.Tensor:
        x = self.attention(self.features(pooled))
        return self.predict(F.relu(self.upsample(x)))
```

For $N$ regions, the head takes $(N,256,14,14)$ and returns $(N,80,28,28)$ logits. A Lite-style head uses 128 channels and 2 convolution layers.

Adaptive pooling selects the feature level from a predicted box. It must use each image's input dimensions to the model, excluding batch padding, to calculate the area ratio:

```python
def adaptive_roi_align(
    pyramid: dict[int, torch.Tensor],
    boxes: list[torch.Tensor],
    image_sizes: list[tuple[int, int]],
    config: CenterMaskConfig,
) -> torch.Tensor:
    """Pool XYXY boxes in list order; image sizes are (height, width)."""
    reference = pyramid[config.min_level]
    if len(boxes) != len(image_sizes) or len(boxes) != reference.shape[0]:
        # each box tensor contains all boxes for one image
        raise ValueError("One box tensor and size are required per image.")
    rois, image_areas = [], []
    # for-loop over each image
    for index, (per_image, (height, width)) in enumerate(zip(boxes, image_sizes)):
        per_image = per_image.to(device=reference.device, dtype=reference.dtype)
        if per_image.ndim != 2 or per_image.shape[1] != 4:
            raise ValueError("Boxes must have shape (N, 4).")
        if not torch.isfinite(per_image).all():
            raise ValueError("Boxes must be finite.")
        if (per_image[:, 2:] <= per_image[:, :2]).any():
            raise ValueError("Boxes must have positive width and height.")
        # define RoI as (image_idx, x1, y1, x2, y2)
        batch_index = per_image.new_full((len(per_image), 1), index)
        rois.append(torch.cat((batch_index, per_image), dim=1))
        # remember the area of the image for each RoI
        image_areas.append(per_image.new_full((len(per_image),), height * width))

    output_shape = (sum(len(b) for b in boxes), reference.shape[1],
                    config.pool_size, config.pool_size)
    if output_shape[0] == 0:
        # no predicted boxes, return empty tensor
        return reference.new_empty(output_shape)
    rois = torch.cat(rois)
    # assign level to each RoI based on the ratio of the box area to image area
    areas = (rois[:, 3] - rois[:, 1]) * (rois[:, 4] - rois[:, 2])
    ratio = torch.cat(image_areas) / areas
    levels = torch.ceil(config.max_level - torch.log2(ratio + 1e-6))
    levels = levels.clamp(config.min_level, config.max_level).long()

    # each box pools the feature from the corresponding level to a fixed size tensor
    pooled = reference.new_zeros(output_shape)
    for level in range(config.min_level, config.max_level + 1):
        indices = (levels == level).nonzero(as_tuple=True)[0]
        if indices.numel():
            pooled[indices] = roi_align(
                pyramid[level], rois[indices],
                output_size=config.pool_size,
                spatial_scale=1.0 / (2 ** level),
                sampling_ratio=config.sampling_ratio,
                aligned=False,
            )
    return pooled
```

In the above, `aligned=False` uses the legacy RoIAlign coordinate convention. Inference must follow the same convention as training.

Finally, this simplified OSA block illustrates aggregation, eSE, and the residual path. Normalization and initialization should be matched to the selected pretrained backbone in a full implementation.

```python
class EffectiveSE(nn.Module):
    def __init__(self, channels: int):
        super().__init__()
        self.project = nn.Conv2d(channels, channels, 1)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        gate = self.project(x.mean(dim=(-2, -1), keepdim=True))
        gate = F.relu6(gate + 3.0) / 6.0
        return x * gate


class OSABlock(nn.Module):
    def __init__(self, in_channels: int, stage_channels: int,
                 out_channels: int, depth: int = 5, residual: bool = True):
        super().__init__()
        if residual and in_channels != out_channels:
            raise ValueError("Identity addition requires matching channels.")
        self.residual = residual
        self.layers = nn.ModuleList([
            nn.Sequential(
                nn.Conv2d(in_channels if i == 0 else stage_channels,
                          stage_channels, 3, padding=1),
                nn.ReLU(inplace=True),
            ) for i in range(depth)
        ])
        self.fuse = nn.Sequential(
            nn.Conv2d(in_channels + depth * stage_channels, out_channels, 1),
            nn.ReLU(inplace=True),
        )
        self.ese = EffectiveSE(out_channels)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        identity = x
        outputs = [x]
        for layer in self.layers:
            x = layer(x)
            outputs.append(x)
        x = self.ese(self.fuse(torch.cat(outputs, dim=1)))
        return x + identity if self.residual else x
```

These blocks expose the distinction between spatial and channel attention directly: `SpatialAttention` produces a gate of shape $(N,1,H,W)$, whereas `EffectiveSE` produces $(N,C,1,1)$. Both multiply features, but they select information along different dimensions.
