### Description:
For Random Forest classification,  a set of features is calculated per line capturing its geometry (i.e., length, number of vertices, azimuth, sinuosity) and its spatial context (i.e., gradients of RGB and DSM underlying the line). Table 1 shows all features being calculated, of which the first two are not used for the classification. These features together with the labels are used to train a Random Forest (RF) classifier. The label refers to a line being a 'boundary' or 'not boundary'. This label needs to manually assigned or can be derived from reference data. The trained classifier predicts boundary likelihoods for unseen testing data for which the same features have been calculated (Figure 1). The classification is based on the open-source [Scikit-learn RF implementation](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html).

<p align="center">
  <img src="https://user-images.githubusercontent.com/28596024/59846890-534a4d80-9361-11e9-8102-cb30fd12c06c.PNG" title="Features calculated per line used by the Random Forest (RF) classifier for boundary classification." width="600">

_Table 1: Features calculated per line used by the Random Forest (RF) classifier for boundary classification._
</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/28596024/59845182-0bc1c280-935d-11e9-9b29-39a06f714cd4.png"   title="Boundary line classification based on Random Forest (RF) to derive boundary likelihoods for MCG lines." width="500">

_Figure 1: Boundary line classification based on Random Forest (RF) to derive boundary likelihoods for MCG lines._
</p>

### Input:
* image segmentation **lines** without attributes `.shp`
* RGB orthoimage **raster** `.tif`
* DSM orthoimage **raster** `.tif` (optional)

### Output:
* image segmentation **lines** with boundary likelihood as attribute `.shp` 

### Steps:
* **Calculate attributes**
* **Label lines**
* **Create and train classifier**
* **Predict boundary likelihoods**

See below for details on each step.
***
***

## Calculate attributes
### Description:
Features used to train the classifier are derived for each line and stored as attributes.
### Input:
* image segmentation **lines** without attributes `.shp`
* RGB orthoimage **raster** `.tif`
* DSM orthoimage **raster** `.tif` (optional)

### Output:
* image segmentation **lines** with attributes `.shp` 

### Steps:
* Download all folders from [GitHub](https://github.com/SCrommelinck/Delineation-Tool/tree/master/v3.0/2_boundary_classification/Random%20Forest%20Classification)


<p align="center">
        <img src='https://user-images.githubusercontent.com/28596024/60014975-8dc62a00-9682-11e9-9fc4-e22f6e03050c.png'  title="Copied folders" width="500"/>
</p>

* Save your input data to `\share\input`

<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60016263-fe227a80-9685-11e9-9f5a-f7a02b0841ac.png"   title="Saved input data" width="500">
</p>

* Set the following parameters in `config\config.json` according to your input data file names :
    * `"SegmentShapeFile"`: name of your image segmentation **lines** without attributes `.shp`
    * `"RGB_RasterFile"`: name of your RGB orthoimage **raster** `.tif`
    * `"DSM_RasterFile"`: name of your DSM orthoimage **raster** `.tif` (optional)

<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60016044-57d67500-9685-11e9-9db2-1b26e856ed88.png"   title="Adjusted config file" width="500">
</p>

* open _Command Prompt_
    * Select the Windows start button > type `cmd`

<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60015301-6d4a9f80-9683-11e9-9e6f-0b3df8cbea0b.png"   title="Command Prompt" width="500">
</p>

* change the command promt's working directory to `\scripts`
    * copy the path to the `\scripts` folder
    * `cd path_to_folder\scripts`

<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60015455-e0ecac80-9683-11e9-9361-f960367b2399.png"   title="Change working directory" width="500">
</p>

* start `main.py` with python 3
    * `python main.py`

<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60015787-9ddf0900-9684-11e9-9efe-38dc01935fe9.png"   title="Start main.py" width="500">
</p>

* start `test` modus
    * `--test`

<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60015824-b2bb9c80-9684-11e9-8fb0-0b604b068ffd.png"   title="Start test modus" width="500">
</p>

* calculate attributes
    * `-a`

<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60016120-88b6aa00-9685-11e9-9a03-04dcf1cf166b.png"   title="Calculate attributes" width="500">
</p>

If you now open the input shapefile `.shp` you saved to `\share\input` in a GIS and check out the attribute table, each line should have the values for all attributes shown in Table 1.

<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60017659-9837f200-9689-11e9-9781-6fcd6beb8335.png"   title="Calculated attributes" width="500">
</p>



***
## Label lines
### Description:

### Input:

### Output:

### Steps:

***
## Create and train classifier
### Description:

### Input:

### Output:

### Steps:

***
## Predict boundary likelihoods
### Description:

### Input:

### Output:

### Steps:

***
### References:
