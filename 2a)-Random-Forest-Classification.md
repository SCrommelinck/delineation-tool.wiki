test### Description:
For Random Forest classification,  a set of features is calculated per line capturing its geometry (i.e., length, number of vertices, azimuth, sinuosity) and its spatial context (i.e., gradients of RGB and DSM underlying the line). Table 1 shows all features being calculated, of which the first two are not used for the classification. These features together with the labels are used to train a Random Forest (RF) classifier. The label refers to a line being a '_boundary_' or '_not boundary_'. This label needs to manually assigned or can be derived from reference data. The trained classifier predicts boundary likelihoods for unseen testing data for which the same features have been calculated (Figure 1). The classification is based on the open-source [Scikit-learn RF implementation](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html).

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
* **Label lines**
* **Calculate attributes**
* **Create and train classifier**
* **Predict boundary likelihoods**

See below for details on each step.
***
***
## Label lines
### Description:
Assign a value of zero (0) or one (1) for each line as _boundary_ attribute. 
* _boundary_= 1 : line is useful for boundary delineation
* _boundary_ = 0: lines is not useful for boundary delineation

The _boundary_ value can be assigned either 
* **manually** by selecting lines and setting their value accordingly or 
* **semi-automatically** by comparing the overlap of the image segmentation lines with cadastral reference lines

### Input:
* image segmentation **lines** without _boundary_ attribute `.shp`

### Output:
* image segmentation **lines** with _boundary_ attribute `.shp`

### Steps:
**Manually:**
* Create the _boundary_ attribute for your input lines. Open attribute table -> New Field

        <img src="https://user-images.githubusercontent.com/28596024/60023092-63ca3300-9695-11e9-8cf6-3c76821a3645.png"   title="Add boundary attribute" width="200">
<br>

* Select lines to be labelled with _boundary_= 1 by clicking on features while pressing _Ctrl_
<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60018416-95d69780-968b-11e9-989c-58867da7fd63.png"   title="Select features" width="700">
</p>

* Open attribute table, toggle editing mode and set _boundary_= 1 for all selected features
<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60018682-42b11480-968c-11e9-82a7-b26a67137c0d.png" title="Set boundary value for selected features" width="500">
</p>

**Semi-automatically:**
This requires cadastral reference data. An additional attribute is calculated that captures the overlap between each line and the buffered cadastral reference.
* Buffer the cadastral reference by a radius distance of e.g. 0.4m
<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60020348-26af7200-9690-11e9-9960-229dd342bc9c.png" title="Buffer cadastral reference" width="500">

        <img src="https://user-images.githubusercontent.com/28596024/60021290-0a143980-9692-11e9-9052-832208b7edac.png" title="Buffer cadastral reference" width="500">
</p>

* Convert the cadastral reference data to a raster format. The raster should have the value 1 at locations of the cadastral reference buffer. Make sure that the resolution (pixel size) of your output raster is smaller than the buffer size you have chosen.
<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60020654-b8b77a80-9690-11e9-859c-8c6b493f8d8f.png" title="Convert vector to raster" width="500">

        <img src="https://user-images.githubusercontent.com/28596024/60021374-316b0680-9692-11e9-9098-af58160a6b4e.png" title="Convert vector to raster" width="500">
</p>

* Save the raster to to `\share\input`
<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60021040-7cd0e500-9691-11e9-884c-8ba88322b1e5.png" width="200">
</p>
* Set `"Ref_RasterFile"` in `config\config.json` to the name of your raster file
<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60022561-5c565a00-9694-11e9-84e6-50de24afa9ac.png" width="500">
</p>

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

<p align="left">
        <img src='https://user-images.githubusercontent.com/28596024/60014975-8dc62a00-9682-11e9-9fc4-e22f6e03050c.png'  title="Copied folders" width="200"/>
</p>

* Save your input data to `\share\input`

<p align="left">
        <img src="https://user-images.githubusercontent.com/28596024/60016263-fe227a80-9685-11e9-9f5a-f7a02b0841ac.png"   title="Saved input data" width="200">
</p>

* Set the following parameters in `config\config.json` according to your input data file names :
    * `"SegmentShapeFile"`: name of your image segmentation **lines** without attributes `.shp`
    * `"RGB_RasterFile"`: name of your RGB orthoimage **raster** `.tif`
    * `"DSM_RasterFile"`: name of your DSM orthoimage **raster** `.tif` (optional)


        <img src="https://user-images.githubusercontent.com/28596024/60023240-b60b5400-9695-11e9-8e08-b460289d7a6c.png"   title="Adjusted config file" width="500">


* open _Command Prompt_
    * Select the Windows start button > type `cmd`

        <img src="https://user-images.githubusercontent.com/28596024/60076237-565d8900-9727-11e9-852f-c7527c6d3e3d.png"   title="Command Prompt" width="500">

* change the command promt's working directory to `\scripts`
    * copy the path to the `\scripts` folder
    * `cd path_to_folder\scripts`

        <img src="https://user-images.githubusercontent.com/28596024/60076292-78efa200-9727-11e9-9e87-196d79013f2f.png"   title="Change working directory" width="500">

* start `main.py` with python 3
    * `python main.py`

        <img src="https://user-images.githubusercontent.com/28596024/60076319-8efd6280-9727-11e9-90db-538c49aa73b0.png"   title="Start main.py" width="700">

* start `test` modus
    * `--test`

        <img src="https://user-images.githubusercontent.com/28596024/60076366-a9374080-9727-11e9-9f7a-ff173ce69177.png"   title="Start test modus" width="700">

* calculate attributes
    * `-a`

        <img src="https://user-images.githubusercontent.com/28596024/60076606-44c8b100-9728-11e9-9d6e-5ddf8628df6b.png"   title="Calculate attributes" width="700">

If you now open the input shapefile `.shp` you saved to `\share\input` in a GIS and check out the attribute table, each line should have new attributes.

<p align="center">
        <img src="https://user-images.githubusercontent.com/28596024/60017982-59566c00-968a-11e9-8af5-e02e46123821.png"   title="Calculated attributes" width="700">
</p>

***
***



## Create and train classifier
### Description:

### Input:

### Output:

### Steps:

***
***

## Predict boundary likelihoods
### Description:

### Input:

### Output:

### Steps:

***
***
### General notes:
* A log file containing information about the data processing is saved as `processing.txt` in `\share\temp`

***
***
### References:
