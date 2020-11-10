## Ship Part Segmentation

Overview: Predict the two segmenting lines between TS and BT, and BT and VS. Combining the whole ship mask, we can get the three parts of the ship: TS, BT, and VS.

### Model
 - The model is a modified version of [HorizonNet](https://github.com/sunset1995/HorizonNet).
 - The basic idea is to predict two lines with the same length as the width of input image. If we regard the boundary between TS/BT or BT/VS as the distance from the curve to image top, the boundary can be represented as a list of distances. The distances are meaningful only when they are inside the ship area. This means that even though we work on a line which spans the entire image, the part to evaluate is those points within the ship. This also motivates us to consider cropping the ship area out of original image and focusing on that.

### Input
 - 