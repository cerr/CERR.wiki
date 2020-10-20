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

JSON-format configuration files are used to specify the input data format, label maps to be exported, and
various pre-processing options (including cropping, resizing, and populating image channels). HDF5 files may be exported in 2-D slice-wise fashion or as a 3-D volume as required by the user. 

### A. Sample configuration file
<img src ="https://github.com/cerr/wiki-images/blob/master/sample_train_params_DL.png" height="550">

* **For training** : Sample JSON configuration files with [basic](https://github.com/cerr/CERR/tree/master/CERR_core/DLSegmentationTraining/sample_train_params.json) and [advanced](https://github.com/cerr/CERR/tree/testing/CERR_core/DLSegmentationTraining/sample_train_params_advanced.json) settings are distributed with CERR.

* **For testing** : See [configuration files](https://github.com/cerr/CERR/tree/master/CERR_core/ModelImplementationLibrary/SegmentationModels/ModelConfigurations)
 for deploying [pre-trained models](https://github.com/cerr/CERR/wiki/Auto-Segmentation-models).

### B. Required fields

1. **inputFileType** : May be "DICOM" or "CERR". 
2. **scan**          : This field contains nested JSON objects to specify scan identifiers and pre-processing parameters. 
                       Settings for multiple scans can be specified as nested lists.
                       
   Required sub-fields: 
   * **identifier**  :  Identifiers are used to determine the series to be exported. Supported identifiers include "imageType" ("CT 
                        SCAN" or "MR"), "seriesDescription", "scanType", and "scanNum". For further details, see 
                        [getScanNumFromIdentifiers.m](https://github.com/cerr/CERR/blob/master/CERR_core/DLSegmentationTraining/getScanNumFromIdentifiers.m).  
 *Note* :  Exported CT images are converted to HU (offset subtracted by default).

 * **<ins>For training only</ins>**

1. **structList**    : List of structures of interest. Corresponding masks are exported for training. 
2. **dataSplit**     : This field is used to randomly split data into training, validation, and testing sets following user-specified proportions. An array of values of the form [%train %val] is expected. Default: [0 0] (testing is assumed).

 * **<ins>For testing only</ins>**

1. **strNameToLabelMap**: List of returned structure names and corresponding numeric labels returned by the segmentation model. Required sub-fields: "structureName" and "value".
`  

### C. Optional fields

Options 1-5 are valid nested members of the "scan" object: 

1. * **view** : List of output image orientations. Supported options: "axial" (default), "sagittal", "coronal" or combination.

2. **resample**      : Dictionary of resampling parameters with fields:  
    * **resolutionXCm, resolutionYcm, resolutionZCm**: Voxel dimensions in cm.  
    * **method**  : Supported methods include "sinc", "linear", "cubic", "spline", "makima", "nearest", and "none". (default). 

3. **crop** : Dictionary of parameters for cropping. Valid fields include:
    * **method**: Supported methods include "crop_fixed_amt","crop_to_bounding_box", "crop_to_str", "crop_around_center", "crop_pt_outline", "crop_sup_inf", and "none" (default). This field may contain a list of supported methods, which are applied sequentially.  Additionally, cropping on slice-wise basis is supported in some cases, viz., "crop_to_bounding_box_2d", "crop_to_str_2d", "crop_pt_outline_2d".                            
    * **params**: Dictionary of parameters required for selected cropping method.  
    * **operator**: Supported values for chaining cropping methods are ""(none),"union" and "intersection".  

  For additional details on supported cropping methods, see [getMaskForModelConfig.m](https://github.com/cerr/CERR/blob/master/CERR_core/DLSegmentationTraining/getMaskForModelConfig.m).

4. **resize** : Dictionary of parameters for resizing with fields:
    * **methods**: Supported methods include "pad2d", "pad3d", "bilinear", "bicubic", "sinc" and "none" (default).
    * **size** : [numRows, numCols]

5. **channels** : Dictionary of parameters for populating image channels. 
    For each channel, the following fields may be specified:
    * **imageType**: Valid options include "original" (default) or any of the [supported](https://github.com/cerr/CERR/wiki/Texture-calculation) image filters along with required parameters.
    * **slice** : Supported options include "current", "current-n" for the 'n'th slice above the current slice, and "current+n", for the 'n'th slice below the current slice.
    * **"intensityOutsideMask**: Replace intensities outside the region of interest (structure used in cropping) with user-specified value.
     E.g.: "intensityOutsideMask" : {"val": 0},

6. **exportedFilePrefix** : Prefix for exported H5 file names. Default: "inputFileName".

7. **passedScanDim** : May be '2D' (one H5 file is written per scan slice) or '3D' (one H5 file for the entire scan volume).  
     *Note*: If multiple channels are specified, the passedScanDim must be '2D'.

* **<ins>Testing only</ins>**
1. **postProc**: List of parameter dictionaries (one per structure) for post-processing segmentations returned by DL models.      
    Supported methods:
    * **getLargestConnComps**:  Returns 'n' largest connected components in structure mask. Parameters: numConnComponents (n). 
    * **getLargestOverlappingComp**: Returns largest connected component that overlaps with input ROI (roiName). Parameters: roiName.
    * **getSegInROI** : Returns intersection of structure with input ROI (roiName). Parameters: roiName.  
      
## Description of pre-processing options
Supported pre-processing methods are described in further detail [here](https://github.com/cerr/CERR/wiki/Image-preprocessing-for-deep-learning-based-segmentation)