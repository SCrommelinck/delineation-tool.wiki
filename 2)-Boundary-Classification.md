### Description:
Boundary classification predicts boundary probabilities for lines obtained through image segmentation. 

### Input:
* image segmentation **lines** without attributes `.shp`

### Output:
* image segmentation **lines** with boundary likelihood as attribute per line `.shp` 

### Steps:
The prediction can be realized through [Random Forest](https://github.com/SCrommelinck/Delineation-Tool/wiki/2a) and [Convolutional Neural Network](https://github.com/SCrommelinck/Delineation-Tool/wiki/2b) classification.