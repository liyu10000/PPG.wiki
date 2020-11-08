## Whole Ship Segmentation

Overview: Apply image segmentation algorithms to detect the ship area in an image.

### Model
 - The model is a UNet based architecture, with ResNet34 as the backbone. 
 - We use an open source package shipped with UNet APIs: [segmentation_models.pytorch](https://github.com/qubvel/segmentation_models.pytorch). If you check the page, you will find there are other backbones available for UNet, and also other image segmentation models such as FPN and DeepLabV3. Given the fact that segmenting ship from an image doesn't require very detailed feature examination and representation learning, we decide to use the popular and well developed model UNet. ResNet34 should be sufficient to encode image features for ship detection.

### Data Preprocessing
 - All raw images are resized to 640 x 480 before feeding to the UNet model. The ratio of image height to width is determined to represent the majority of aspect ratios of given images. 