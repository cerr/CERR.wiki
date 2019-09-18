CERR's facilitates data export from DICOM or CERR-format files to HDF5 for training Deep Learning-based auto-segmentation models. 

## Data Export Configuration

JSON-format configuration files are used to specify the input data format, data locations, labels to be exported and
various pre-processing options (including cropping, resizing and populating image channels). The exported files correspond to 2-D slices processed following user-specified configurations in HDF5 format. 

Sample configuration file: https://github.com/cerr/CERR/tree/master/CERR_core/DLSegmentationTraining/sample_train_params.json

## Required fields

* **inputFileType** : May be 'DICOM' and 'CERR'. 

* **structList**    : List of the names of structures to be segmented.

* **dataSplit**     : Vector of values of the form [%train %val], indicating proportions of files in exported training, 
                      validation, and test sets.  
                      NOTE: If unspecified, all the data is assumed to belong to the test dataset.

* **imageSizeForModel** : Image size expected by model.

* **resample**         : Dictionary of resampling parameters  
                         -resolutionXCm, resolutionYcm, resolutionZCm: Voxel dimensions in cm  
                         -method  : Supported methods include 'sinc', 'none'.

* **resize** : Dictionary with field 'method'. Supported methods include 'pad2d', 'pad3d', 'bilinear', 'sinc' and 'none'.

* **crop** : Dictionary of parameters for cropping  
              - method: Supported methods include 'crop_fixed_amt','crop_to_bounding_box', 'crop_to_str', 'crop_around_center', and 'none'. This field may be a list of supported methods, which are applied sequentially.  
             - params: Pass additional parameters required for specified cropping method.  
             - operator : Supported operators for chaining sequential cropping schemes are 'union' and 'intersection'.  

* **channels** : Dictionary of parameters for populating image channels
              - number: Specify number of channels in exported images
'crop_around_center', and 'none'. This field may be a list of supported methods, which are applied sequentially.  
             - params: Pass additional parameters required for specified cropping method.  
             - operator : Supported operators for chaining sequential cropping schemes are 'union' and 'intersection'.

  
## Details of pre-processing options

The following pre-processing options are currently supported by CERR:

 ### 1. Resampling  
 CERR supports sinc resampling to smoothly interpolate images to the voxel resolution (in cm) specified by the user.

 ### 2. Cropping

 * **crop_fixed_amt** : Crop to user-input extents (row_start, row_end, column_start, column_end, slice_start,  slice_end). 	

Original image             |  Crop by fixed amount [100,400, 50,450]
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_fixed_amt.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_fixed_amt.png)

 * **crop_to_bounding_box** :  Crop to bounding box enclosing one the structures to be segmented.

Original image             |  Crop to bounding box around parotid gland
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_fixed_amt.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_to_str.png)

 * **crop_to_str**          :  Crop to bounding box enclosing any available structure.

Original image             |  Crop to bounding box around lungs
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_fixed_amt.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_pt_bounding_box.png)

 * **crop_around_center**   :  Crop by user-input margin from the center of the image. 

Original H&N CT image             |  Crop to shoulders
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_fixed_amt.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_around_center.png)

 * **crop_pt_outline**      :  Automatically extract patient outline and crop to bounding box.

Original H&N CT image             |  Crop to bounding box around patient outline
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_shoulders.png)  |  ![](https://github.com/aditiiyer/wiki-images/blob/master/crop_pt_outline.png)

* **crop_shoulders**        :  Automatically crop head and neck scan to shoulders.

Original H&N CT image             |  Crop to shoulders
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_shoulders.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_shoulders.png)

 
   Multiple cropping operations can be applied sequentially using the union and intersection operators as in the example below.

 ### 3. Resizing
 CERR supports resizing images by padding in 2D or 3D, or using bilinear or sinc interpolation.

 ### 4. Populating image channels
 CERR currently supports various transformations and methods of populating image channels for training Deep Learning models using multi-channel images. Supported transformations include permutation from axial to sagittal and coronal orientations. Supported options for populating channels include repetition, 2.5D (N consecutive slices), and multi-scan methods.

