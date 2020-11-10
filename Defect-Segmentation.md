## Defect Segmentation
Overview: Apply image segmentation algorithms to detect defects.

### Model
 - The model is a UNet based architecture, with ResNet34 as the backbone.
 - Similar to whole ship segmentation, we use the open source package with UNet API: [segmentation_models.pytorch](https://github.com/qubvel/segmentation_models.pytorch).