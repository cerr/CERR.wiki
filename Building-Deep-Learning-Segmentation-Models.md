CERR facilitates data pre-processing and export to HDF5 format for training Deep Learning-based auto-segmentation models, beginning with DICOM or CERR-format files. 

## Pipeline
<img src ="https://github.com/cerr/wiki-images/blob/master/DL_preprocessing_pipeline.png" width="1000">

## Usage

``` matlab
paramFilename = 'path/to/configuration/file';
inputDir = 'path/to/input/files';                    %Directory with DICOM or CERR-format files.
outputDir = 'path/to/output/directory';
prepareSegDataset(paramFilename,inputDir,outputDir);
```
## User configurations

JSON-format configuration files are used to specify input data format, label maps to be exported, and
various pre-processing options (including cropping, resizing, and populating image channels). HDF5 files may be exported in 2-D slice-wise fashion or as a 3-D volume as required by the user. 

### A. Sample configuration file
<img src ="https://github.com/cerr/wiki-images/blob/master/sample_train_params_DL.png" height="550">

Sample JSON configuration files with [basic](https://github.com/cerr/CERR/tree/master/CERR_core/DLSegmentationTraining/sample_train_params.json) and [advanced](https://github.com/cerr/CERR/tree/master/CERR_core/DLSegmentationTraining/sample_train_params_advanced.json) settings are distributed with CERR.

### B. Required fields (for training)

1. **inputFileType** : May be "DICOM" or "CERR". 
2. **structList**    : List of structures of interest for training. 
3. **dataSplit**     : This field is used to randomly split data into training, validation, and testing sets following 
                      user-specified proportions. A vector of values of the form [%train %val] is expected. Default: [0 0] 
                      (testing is assumed).
4. **scan**          : This field contains nested JSON objects, specifying scan identifiers and pre-processing parameters. 
                       A list of such objects should be configured corresponding to each input scan volume. 
                       
   Required sub-fields: 
   * **identifier**  :  Identifiers are used to determine the series to be exported. Supported identifiers include "imageType" ("CT 
                        SCAN" or "MR"), "seriesDescription", "scanType", and "scanNum". For further details, see 
                        [getScanNumFromIdentifiers.m](https://github.com/cerr/CERR/blob/master/CERR_core/DLSegmentationTraining/getScanNumFromIdentifiers.m). 
   * **view**  : List of output image orientations. Supported options: "axial" (default), "sagittal", and "coronal".

  *Note* :  Exported CT images are converted to HU (offset subtracted by default). 

### C. Optional fields

Options 1-4 are valid nested members of the "scan" object: 

1. **resample**      : Dictionary of resampling parameters  
    * **resolutionXCm, resolutionYcm, resolutionZCm**: Voxel dimensions in cm.  
    * **method**  : Supported methods include "sinc", "linear", "cubic", "spline", "makima", "nearest", and "none". (default). 

2. **crop** : Dictionary of parameters for cropping. Valid fields include:
    * **method**: Supported methods include "crop_fixed_amt","crop_to_bounding_box", "crop_to_str", "crop_around_center", "crop_pt_outline", "crop_sup_inf", and "none" (default). This field may contain a list of supported methods, which are applied sequentially.  Additionally, cropping on slice-wise basis is supported in some cases, viz., "crop_to_bounding_box_2d", "crop_to_str_2d", "crop_pt_outline_2d".                            
    * **params**: Dictionary of parameters required for selected cropping method.  
    * **operator**: Supported values for chaining cropping methods are ""(none),"union" and "intersection".  

  For additional details on supported cropping methods, see [getMaskForModelConfig.m] 
  (https://github.com/cerr/CERR/blob/master/CERR_core/DLSegmentationTraining/getMaskForModelConfig.m).

3. **resize** : Dictionary of parameters for resizing. Valid fields include:
    * **methods**: Supported methods include "pad2d", "pad3d", "bilinear", "bicubic", "sinc" and "none" (default).
    * **size** : [numRows, numCols]

4. **channels** : Dictionary of parameters for populating image channels. 
    For each channel, the following fields may be specified:
    * **imageType**: Valid options include "original" (default) or any of the [supported](https://github.com/cerr/CERR/wiki/Texture-calculation) image filters along with required parameters.
    * **slice** : Supported options include "current", "current-n" for the 'n'th slice above the current slice, and "current+n", for the 'n'th slice below the current slice.
    * **"intensityOutsideMask**: Replace intensities outside the structure used for cropping with specified value.
     E.g.: "intensityOutsideMask" : {"val": 0},

5. **exportedFilePrefix** : Prefix for output file name. Default: "inputFileName".

6. **passedScanDim** : May be '2D' (one H5 file is written per scan slice) or '3D' (one H5 file for the entire scan volume).  
     Note: If multiple channels are specified, the passedScanDim *must* be '2D'.

## Description of pre-processing options

The following pre-processing options are currently supported:

 ### A. Resampling  
 CERR supports resampling to smoothly interpolate images to the voxel resolution (in cm) specified by the user through any of the following methods: sinc, linear, cubic, spline, makima, nearest.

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

* **crop_sup_inf**        : Restrict superior & inferior extents based on user-input structure mask.
 
   Multiple cropping operations can be chained by providing a list of cropping operations(to be applied sequentially) and 
   associated operators (union, intersection).

 ### C. Resizing
 CERR supports resizing images through any of the following methods:

 * **none** : No resizing (default).  
 * **pad2d** : Pad with zeros around the bounding box computed on each slice. Used with 2D (slice-wise) crop options.
 * **pad3d** : Pad with zeros around the bounding box computed across slices.  
 Interpolation methods -  'bilinear', 'bicubic' ,'sinc'.  

* *Note*: To resize by padding, the input image dimensions (following cropping, if selected) are required to be smaller than the target dimensions. 

 ### D. Transforming image orientation
 Images may be exported in axial, sagittal and coronal orientations as specified through the "view" field.
 *Note*: Input scans are assumed to be in axial orientation.

 ### E. Populating image channels
 Image channels are specified as a list, with each member the "imageType" and "slice" subfields. The image type field can be used to populate 
 channels with the original or [filtered](https://github.com/cerr/CERR/wiki/Texture-calculation) images. Each channel may populated with the 
 current, previous (current-n) or following (current+n) images as defined 
 in the "slice" field.
