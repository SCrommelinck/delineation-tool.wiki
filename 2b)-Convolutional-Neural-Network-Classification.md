### Description:
CNN classification is based on pre-trained state-of-the-art tile-based CNNs ([Figure 1](#Figure1)). We reformulate our problem of generating boundary likelihoods for MCG lines to be solvable by a tile-based CNN as follows: at first, image tiles of 224 x 224 pixels centered on an MCG line are cropped from the orthoimage. 224 x 224 x 3 is the standard size of images required by the used CNN. A tile is labelled as _boundary_ if the center pixel covering an MCG line overlaps with the cadastral reference buffer. A tile is created every 5 m along an MCG line. Decreasing this distance would increase overlap and thus redundancy of image content per tile. Increasing this distance would reduce the number of tiles and thus the number of training data. With these settings, we generate 1.5 million tiles surrounding MCG pixels of which 5% are labelled as _boundary_ and 95% as _not boundary_. After training, the CNN predicts boundary likelihoods for unseen testing areas. The likelihoods of all tiles per MCG line are averaged based on the 97th percentile. This value aligns with the distribution of _boundary_ and _not boundary_ lines in the training data. We use a pre-trained CNN architecture. We apply transfer learning by adding additional trainable layers: a global spatial average pooling layer, a fully connected layer with rectified linear unit (ReLU) activation, a dropout layer, and a logistic layer with softmax activation. Only these last layers are trainable. The classification is based on the [open-source Keras CNN implementation](https://keras.io/applications/#vgg19).

<p align="center">
<img src="https://user-images.githubusercontent.com/28596024/64768862-84927e00-d54a-11e9-92a7-3189e4f87215.png"   title="Boundary line classification based on Convolutional Neural Networks (CNN) to derive boundary likelihoods for MCG lines." width="500">

<p align="center">
<a name="Figure1"><font size="1">Figure 1:</a> Boundary line classification based on Random Forest (RF) to derive boundary likelihoods for MCG lines.
</p>

### Input:
* image segmentation **lines** without attributes (`.shp`)
* cadastral reference **lines** (`.shp`)
* RGB orthoimage **raster** (`.tif`)

### Output:
* image segmentation **lines** with boundary likelihood as attribute (`.shp`) 

### Steps:
1. [**Prepare training data**](#Prepare-training-data)
2. [**Train and apply classifier**](#Train-classifier)
3. [**Predict boundary likelihoods**](#Predict-boundary-likelihood)
* [**General notes**](#General-notes)
* [**References**](#References)


***
***
## <a name="Prepare-training-data"></a>1. Prepare training data
### Goal:
Create _boundary_ and _no boundary_ tiles for training data. 
* _boundary_ = tile has MCG line and cadastral reference line in center pixel
* _no boundary_ = **0** : tile has MCG line, but no cadastral reference line in center pixel

### Input:
* image segmentation **lines** (`.shp`)
* cadastral reference **lines** (`.shp`)
* RGB orthoimage **raster** (`.tif`)

### Output:
* image **raster** tiles of 224x224x3 sorted into _boundary_ and _no boundary_ folder (`.tif`)

### Steps:
* Buffer cadastral reference lines
* Rasterize image segmentation **lines** (`.shp`) and buffered cadastral reference **lines** (`.shp`)
* Merge input data to a 5-band-raster
    * RGB red channel
    * RGB green channel  
    * RGB blue channel  
    * buffered cadastral reference
    * image segmentation
    
        `merge_command = ["python", "gdal_merge.py", "-o", "5bandraster.tif", "orthoimage_red.tif", "orthoimage_green.tif", "orthoimage_blue.tif", "cadastral_reference_buffered.tif", "MCG_lines.tif","-separate"]`
* Convert MCG lines to points
    * QGIS: `Points Along Geometry`
    
        <img src="https://user-images.githubusercontent.com/28596024/64772879-a7746080-d551-11e9-887f-cf55dcd35645.png" width="300">
    
* Create raster tiles around each MCG point and save to  _boundary_ and _no boundary_ folders
    * run [`generateTrainingdata.py`](https://github.com/SCrommelinck/Delineation-Tool/blob/master/v3.0/2_boundary_classification/Convolutional%20Neural%20Network%20Classification/generateTrainingdata.py)

***
***
## <a name="Train-classifier"></a>2. Train and apply classifier
### Goal:
To create a classifier model based on training data and apply it to testing data.
### Input:
* 5-band image tiles **raster** (`.tif`) for training and testing

### Output:
* 5-band image tiles **raster** (`.tif`) for testing with prediction

### Steps:
* run [`CNN.py`](https://github.com/SCrommelinck/Delineation-Tool/blob/master/v3.0/2_boundary_classification/Convolutional%20Neural%20Network%20Classification/CNN.py)

***
***

## <a name="Predict-boundary-likelihood"></a>3. Predict boundary likelihoods
### Goal:
To merge boundary likelihood prediction for all tiles per MCG line.

### Input:
* 5-band image tiles **raster** (`.tif`) for testing with prediction
* image segmentation **lines** withou attributes (`.shp`) 

### Output:
* image segmentation **lines** with predicted _boundary_ label (`.shp`) 

### Steps:
* run [`CNN2Lines.py`](https://github.com/SCrommelinck/Delineation-Tool/blob/master/v3.0/2_boundary_classification/Convolutional%20Neural%20Network%20Classification/CNN2Lines.py)
***
***
### General notes:
The wiki for the CNN classification is less detailed compared to all other wiki sections. We recommend using RF classification, as it is requires less computing power and memory. However, the CNN classification showed slightly better accuracy results, which are described in detail in a scientific publication that is currently under review.

***
***
### References:
* The GIS used for this wiki is the open source [QGIS](https://qgis.org).