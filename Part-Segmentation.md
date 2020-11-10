## Ship Part Segmentation

Overview: Predict the two segmenting lines between TS and BT, and BT and VS. Combining the whole ship mask, we can get the three parts of the ship: TS, BT, and VS.

### Model
 - The model builds upon [HorizonNet](https://github.com/sunset1995/HorizonNet), with some major changes.
 - The basic idea is to predict two lines with the same length as the width of input image. If we regard the boundary between TS/BT or BT/VS as the distance from the curve to image top, the boundary can be represented as a list of distances. The distances are meaningful only when they are inside the ship area. This means that even though we work on a line which spans the entire image, the part to evaluate is those points within the ship. This also motivates us to consider cropping the ship area out of original image and focusing on that.

### Input
 - **Images**: ships are cropped based on whole ship masks, and resized to 640x480.
 - **Labels**: txt files containing the list of distances representing line segments for TS/BT and BT/VS boundaries. Extra information is also needed, including the original size of image, and the position where cropping is performed, so that the cropped ship or predicted parts can be placed back to the original image. Labels are only used at training. As we will see in data preprocessing section, the txt files are stilled generated at testing phase, because image size and crop position information are still useful. The list of distances in this case will be initialized as all zeros and get ignored.

### Output
 - **Labels**: txt files with predicted list of distances representing line segments. Note the length of the list is 640. Have to resize and fit into the cropped ship. The txt files have the same format as input txts. Only the distance data will be used.
 - Curves: Blank images with two curves are also generated for visualization purposes. The size of images is 640x480, and it corresponds the cropped ship.

### Training Data
 - Currently we have 140 labeled image/label pairs.

### Data Preprocessing
Data Preprocessing is quite different in making training data and testing data. Generally, making training data contains three major steps whereas making testing data only needs one step.

#### Make training data
1. Prepare label files. 

Since label files for part segmentation come in different formats, we prefer an uniform label format to start with. It is the json format that can be opened and edited by an open-source annotation tool [labelme](https://github.com/wkentaro/labelme). The reason we choose to convert to the `labelme` format is that we found the raw labels sometimes have to be modified to fit into current setup of inputs. For example, we expect the curve to cover the entire boundary between TS/BT or BT/VS. In some cases we have to manually extend the curve a little bit.

We wrote a short script to convert the csv files to json files. It is in `segpart/preprocess.py:csv_to_json`. 