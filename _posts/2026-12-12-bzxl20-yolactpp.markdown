---
layout: post
title: "Bolya et al (2020) YOLACT++"
date: 2026-12-12
category: paper
tags: code
bibtex:
  type: article
  title: "YOLACT++: Better Real-time Instance Segmentation"
  author: "Daniel Bolya and Chong Zhou and Fanyi Xiao and Yong Jae Lee"
  journal: "IEEE Transactions on Pattern Analysis and Machine Intelligence"
  year: 2020
  arxiv: 1912.06218
  github: https://github.com/dbolya/yolact
---

This paper is an extension of the [YOLACT](/2025-06-22-bzxl19-yolact). It adds deformable convolutions, improved prediction head anchor scales and aspect ratios, and a lightweight branch to score predicted masks directly to improve mask quality. The improved model still predicts the prototype masks and the classes, boxes, and mask coefficients in parallel branches. Then the output masks are assembled using the same $M=\sigma(PC^\top)$. The fast NMS and semantic branch to help training still remains.

The paper reports that YOLACT++ with ResNet-101 backbone achieves 34.6 Mask AP compared to 29.8 in YOLACT. The model runs slower, at 27.3 FPS compared to 33.5 FPS in YOLACT.

## Deformable Convolutions

This is used in the backbone. An ordinary 3x3 convolution samples a fixed grid around each output location:

$$
y(i,j)=\sum_{\Delta i=-1}^{1}\sum_{\Delta j=-1}^{1}\ w_{i,j} x(i+\Delta i,j+\Delta j).
$$

[Deformable convolution](https://arxiv.org/abs/1811.11168) allows the sampling grid to be displaced:

$$
y(i,j)=\sum_{\Delta i=-1}^{1}\sum_{\Delta j=-1}^{1}\ w_{i,j} x(i+\Delta i+o_{i,j},j+\Delta j+o_{i,j}).
$$

where $o(i,j)$ is the learned displacement. This lets the sampling pattern adapt to object geometry, such as an elongated or rotated object.

The deformable convolution implementation is provided by [torchvision](https://docs.pytorch.org/vision/main/generated/torchvision.ops.deform_conv2d.html). It takes not only the offset but also a mask to apply for each position in the convolution kernel. The offsets and masks are learned through `self.conv_offset_mask` in the code below:

```python
from torchvision.ops import box_convert, box_iou, deform_conv2d

class ModulatedDeformConv(nn.Conv2d):
    """DCNv2 using torchvision with the upstream parameter layout."""

    def __init__(self, conv: nn.Conv2d):
        super().__init__(conv.in_channels, conv.out_channels, 3, stride=conv.stride, padding=1)
        self.conv_offset_mask = nn.Conv2d(conv.in_channels, 27, 3, stride=conv.stride, padding=1)
        with torch.no_grad():
            self.weight.copy_(conv.weight)
            self.bias.zero_()
            self.conv_offset_mask.weight.zero_()
            self.conv_offset_mask.bias.zero_()

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Each of the nine kernel positions has two offsets and one modulation value.
        offset, mask = self.conv_offset_mask(x).split((18, 9), dim=1)
        return deform_conv2d(
            x,
            offset,
            self.weight,
            self.bias,
            stride=self.stride,
            padding=self.padding,
            mask=mask.sigmoid(),
        )

class YOLACTBackbone(nn.Module):
    """Extract C3-C5 features from ResNet-50 or ResNet-101.

    The deformable mode uses the YOLACT++ DCNv2 placement for the selected depth.
    """

    def __init__(self, depth: int, deformable: bool):
        super().__init__()
        resnet = (resnet50 if depth == 50 else resnet101)(weights=None)
        self.conv1 = resnet.conv1
        self.bn1 = resnet.bn1
        self.relu = resnet.relu
        self.maxpool = resnet.maxpool
        self.layers = nn.ModuleList([resnet.layer1, resnet.layer2, resnet.layer3, resnet.layer4])
        if deformable:
            # ResNet-50 uses every block in C3-C5. ResNet-101 uses every third one.
            interval = 1 if depth == 50 else 3
            for stage in self.layers[1:]:
                for index in range(0, len(stage), interval):
                    stage[index].conv2 = ModulatedDeformConv(stage[index].conv2)

    def forward(self, x: torch.Tensor) -> list[torch.Tensor]:
        x = self.maxpool(self.relu(self.bn1(self.conv1(x))))
        x = self.layers[0](x)
        features = []
        for stage in self.layers[1:]:
            x = stage(x)
            features.append(x)
        return features
```

A regular 3x3 convolution samples 9 points on a fixed grid around each output location. A deformable convolution predicts an (x, y) offset for each of those nine points. If a point moves between pixels, bilinear interpolation supplies its value. The layer then combines the nine sampled values using its convolution kernel weights.

For a 3x3 kernel, the unmodulated layer predicts 18 offsets per output location: two coordinates for each of 9 points. A modulated layer also predicts 9 additional scalars, one per point, to control how much each sample contributes. Those are the extra 9 values in the 27-channel output of the above `conv_offset_mask`.

The resulting features from backbone serve both detection and prototype generation better. The improvement therefore affects boxes, classifications, and masks.

Deformable convolutions are more expensive than ordinary convolutions. The paper uses them at every third block of ResNet-101 to reduce their runtime cost.

## Anchor scales

The FPN generates features P3 to P7 and the base scale used in YOLACT is $s_\ell=\{24, 48, 96, 192, 384\)$, respectively. YOLACT++ three scales for each level, $s_\ell, 2^{1/3}s_\ell, 2^{2/3}s_\ell$. In P3, this means the scales 24, 30.2, 38.1 are used. With the three aspect ratios and three scales, there are 9 anchors per location. Compared to the 19248 anchors from an 550x550 image, we now have $9(69^2+35^2+18^2+9^2+5^2)=57744$ anchors in YOLACT++.

The more anchors gives the groundtruth objects more candidates to match a suitable anchor.

## Mask rescoring

YOLACT++ adds a mask IOU prediction head, defined as follows:

```python
class FastMaskIoUNet(nn.Module):
    """Estimate class-specific mask IoU directly from assembled, cropped masks."""

    def __init__(self, num_classes: int):
        super().__init__()
        layers = []
        channels = 1
        for out_channels in (8, 16, 32, 64, 128):
            layers.extend((nn.Conv2d(channels, out_channels, 3, stride=2), nn.ReLU()))
            channels = out_channels
        layers.extend((nn.Conv2d(channels, num_classes, 1), nn.ReLU()))
        self.maskiou_net = nn.Sequential(*layers)

    def forward(self, masks: torch.Tensor) -> torch.Tensor:
        height, width = masks.shape[-2:]
        # Five unpadded stride-2 convs require at least 63 pixels per axis.
        masks = F.pad(masks[:, None], (0, max(0, 63 - width), 0, max(0, 63 - height)))
        return self.maskiou_net(masks).amax(dim=(-2, -1))
```

During inference, the mask IOU prediction head will process the cropped probability mask (of shape $(N,H,W)$ with $H=W=138$) before upsampling and thresholding. It returns a tensor of shape $(N,C)$ for $N$ masks and $C$ classes. Then the elements corresponding to the predicted classes are selected, and transformed to a vector (the *mask quality estimates*). This vector is then multiplied elementwise to form `mask_scores`:

```python
class YOLACT(nn.Module):
  ...
  def _inference(...):
      ...
      if self.maskiou_net is not None:
          # Multiply class confidence by predicted mask IoU to obtain the mask score.
          mask_scores = scores
          if len(keep):
              quality = (
                  self.maskiou_net(masks.to(proto.dtype))
                  .gather(1, classes[:, None])
                  .squeeze(1)
              )
              mask_scores = scores * quality.float().clamp(0, 1)
          result.mask_scores = mask_scores
      ...
```

The mask scores are additional information returned to help the inference code to further select the masks to use. For example, in the COCO evaluator, the mask scores (instead of class confidence score) are used to rank the output in calculating the segmentation AP.

During training, the mask IOU prediction head is used only in the loss calculation. It estimates the mask IoU (comparing the predicted mask to groundtruth mask) and contributes to the mask IoU loss:

```python
class YOLACT(nn.Module):
  ...
  def _loss(...):
      ...
      if self.maskiou_net is not None:
          # Train the quality head against the IoU of each binarized mask and its target.
          target_area = target_masks.sum(dim=(-2, -1))
          keep = target_area > self.config.mask_iou_min_area
          if keep.any():
              masks_for_iou = mask_logits[keep].sigmoid() * crop[keep]
              with torch.no_grad():
                  predicted = masks_for_iou > 0.5
                  intersection = (predicted * target_masks[keep]).sum(dim=(-2, -1))
                  union = predicted.sum(dim=(-2, -1)) + target_area[keep] - intersection
                  iou_target = intersection / union.clamp_min(1)
              quality = self.maskiou_net(masks_for_iou.to(proto.dtype))
              # Anchor labels are one-based for foreground. MaskIoU outputs are zero-based.
              mask_classes = labels[positive[keep], None] - 1
              predicted_iou = quality.gather(1, mask_classes).squeeze(1)
              mask_iou_loss = mask_iou_loss + F.smooth_l1_loss(
                  predicted_iou.float(), iou_target, reduction="sum"
              )
      ...
```

The IoU target is computed without gradients from the groundtruth. The predicted masks are transformed to probability masks (0 to 1) and cropped by the groundtruth box, then feed into the mask IoU prediction head. The predicted IoU is then compared to the target IoU using Smooth L1 loss. If the target mask is too small, it is not contributed to the mask IoU loss. In the cases that such small target masks exists, the mask IoU loss will be underweighted, as the loss used in backpropagation is divided by the number of positive anchors.

Mask IoU loss is separate alongside the regular pixelwise mask loss. That lets the IoU loss also send gradients back to the mask coefficients and prototypes.
