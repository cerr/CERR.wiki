CERR facilitates data pre-processing and export to HDF5 format for training Deep Learning-based auto-segmentation models, beginning with DICOM or CERR-format files. 

## Pipeline
<img src ="https://github.com/cerr/wiki-images/blob/master/DL_preprocessing_pipeline.png" width="1500">

## Usage

``` matlab
paramFilename = 'path/to/configuration/file';
inputDir = 'path/to/input/files';                    %Directory with DICOM or CERR-format files.
outputDir = 'path/to/output/directory';
prepareSegDataset(paramFilename,inputDir,outputDir);
```
## User configurations

JSON-format configuration files are used to specify the input data format, data locations, labels to be exported, and
various pre-processing options (including cropping, resizing, and populating image channels). HDF5 files may be exported in 2-D slice-wise fashion or as a 3-D volume as required by the user. 

### A. Sample configuration file
<img src ="https://github.com/cerr/wiki-images/blob/master/sample_train_params_DL.png" height="550">

Access sample file at: https://github.com/cerr/CERR/tree/master/CERR_core/DLSegmentationTraining/sample_train_params.json

### B. Required fields (for training)

1. **inputFileType** : May be 'DICOM' or 'CERR'. 
2. **structList**    : List of structure names for training. This field is not required when specifying configurations for inference.
3. **dataSplit**     : This field is used to randomly split data into training, validation, and testing sets following 
                      user-specified proportions. A vector of values of the form [%train %val] is expected. Default: [0 0] 
                      (testing is assumed).

### C. Optional fields

1. **resample**      : Dictionary of resampling parameters  
    * **resolutionXCm, resolutionYcm, resolutionZCm**: Voxel dimensions in cm  
    * **method**  : Supported methods include 'sinc', 'none' (default).

2. **resize** : Dictionary with fields 'method' and 'size'.
    * **methods**: Supported methods include 'pad2d', 'pad3d', 'bilinear', 'bicubic', 'sinc' and 'none' (default).
    * **size** : [numRows, numCols]

3. **crop** : Dictionary of parameters for cropping  
    * **method**: Supported methods include 'crop_fixed_amt','crop_to_bounding_box', 'crop_to_str', 'crop_around_center', 'crop_pt_outline', 'crop_shoulders', 'crop_sup_inf', and 'none' (default). This field may be a list of supported methods, which are applied sequentially.  
Additionally, cropping on slice-wise basis is supported for some cases, viz., 'crop_to_bounding_box_2d', 'crop_to_str_2d', 'crop_pt_outline_2d'.                            
    * **params**: Pass additional parameters required for specified cropping method.  
    * **operator**: Supported operators for chaining sequential cropping schemes are 'union' and 'intersection'.  

4. **channels** : Dictionary of parameters for populating image channels. 
    For each channel, the following fields may be specified:
    * **imageType**: Specify transformations to image orientation. Supported options: 'coronal', 'sagittal', 'none' (defaults to axial orientation).
    * **slice** : Supported options include 'current', 'current-n' for n slices above the current slice, and'current+n', which is 'n' slices the current slice.


## Description of pre-processing options

The following pre-processing options are currently supported:

 ### A. Resampling  
 CERR supports sinc resampling to smoothly interpolate images to the voxel resolution (in cm) specified by the user.

 ### B. Cropping

 * **crop_fixed_amt** : Crop to user-input extents (row_start, row_end, column_start, column_end, slice_start,  slice_end). 	

Original image             |  Crop by fixed amount [100,400, 50,450]
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_fixed_amt.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_fixed_amt.png)

 * **crop_to_bounding_box** :  Crop to bounding box enclosing one the structures to be segmented. Bounding box extents are computed from 3D mask (uniform across slices).
 * **crop_to_bounding_box_2d** :  Crop to bounding box enclosing one the structures to be segmented. Bounding box extents are computed on each slice.

Original image             |  Crop to bounding box around parotid gland
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_to_bounding_box.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_to_str.png)


 * **crop_to_str**          :  Crop to bounding box enclosing any available structure. Bounding box extents are computed from 3D mask (uniform across slices).
 * **crop_to_str_2d**          :  Crop to bounding box enclosing any available structure. Bounding box extents are computed on each slice.

Original image             |  Crop to bounding box around lungs
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_fixed_amt.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_pt_bounding_box.png)

 * **crop_around_center**   :  Crop by user-input margin from the center of the image. 

Original H&N CT image             |  Crop around center
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_fixed_amt.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_around_center.png)

 * **crop_pt_outline**      :  Automatically extract patient outline and crop to bounding box. Bounding box extents are computed from 3D mask (uniform across slices).
* **crop_pt_outline_2d**      :  Automatically extract patient outline and crop to bounding box. Bounding box extents are computed on each slice.

Original H&N CT image             |  Crop to bounding box around patient outline
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_shoulders.png)  |  ![](https://github.com/aditiiyer/wiki-images/blob/master/crop_pt_outline.png)

* **crop_shoulders**        :  Automatically crop head and neck scans to the shoulders.

Original H&N CT image             |  Crop to shoulders
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_shoulders.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_shoulders.png)

* **crop_sup_inf**        : Restrict superior & inferior extents based on user-input structure mask.
 
   Multiple cropping operations can be applied sequentially using the union and intersection operators as in the sample configuration provided.

 ### C. Resizing
 CERR supports resizing images by padding in 2D or 3D, or using bilinear, sinc or bicubic interpolation methods.

 none -  No resizing (default).  
 pad2d - Pad with zeros around the bounding box computed on each slice. Used with 2D (slice-wise) crop options.
 pad3d - Pad with zeros around the bounding box computed across slices.  
 Interpolation methods -  'bilinear', 'bicubic' ,'sinc'.  

* Note: To resize by padding, the input image dimensions (following cropping, if selected) are required to be smaller than the target dimensions. 

 ### D. Populating image channels
 CERR currently supports various transformations and methods of populating image channels for training Deep Learning models using multi-channel images.Supported transformations include permutation from axial to sagittal and coronal orientations. Supported options for populating channels include repetition, 2.5D (3 consecutive slices), and multi-scan methods.
