## User configurations

JSON-format configuration files are used to specify the input data format, label maps to be exported, and
various pre-processing options (including cropping, resizing, and populating image channels). Processed data may be exported to NIfTI (3D volume), NRRD (3D volume) or HDF5 (2-D slice-wise fashion or 3-D volume) format, as required by the user. 

## Sample configuration files


| JSON outline          |  Sample settings for training            |
:----------:|:-------------:
<img src="https://github.com/aditiiyer/wiki-images/blob/master/json_outline.png" width="450" alt="JSON outline" title="JSON outline"/> | <img src="https://github.com/aditiiyer/wiki-images/blob/master/sample_train_params_DL.png" alt="Sample settings for training" title="Sample settings for training"/>

<p align="center">
<b>Sample settings for testing</b>
</p>
<p align="center">
<img src ="https://github.com/aditiiyer/wiki-images/blob/master/sample_test_params_DL.png" width="900">
</p>

* **For training** : Sample JSON configuration files with [basic](https://github.com/cerr/CERR/tree/master/CERR_core/DLSegmentationTraining/sample_train_params.json) and [advanced](https://github.com/cerr/CERR/tree/testing/CERR_core/DLSegmentationTraining/sample_train_params_advanced.json) settings are distributed with CERR.

* **For inference** : See [configuration files](https://github.com/cerr/CERR/tree/master/CERR_core/ModelImplementationLibrary/SegmentationModels/ModelConfigurations)
 for deploying [pre-trained models](https://github.com/cerr/CERR/wiki/Auto-Segmentation-models).


## I/O
* Supported input types: "scan", "structure"
* Supported output types: "labelMap"  


## Required input settings

1. ***inputFileType*** : May be "DICOM" or "CERR". 
2. ***scan***          : This field contains nested JSON objects specifying scan identifiers and pre-processing parameters. 
                       Settings for multiple scans can be input using nested lists.  
                       *Note* :  Exported CT images are converted to HU (offset subtracted by default).

   **Required sub-fields**
   * ***identifier***  :  Identifiers are used to determine the series to be exported. Supported identifiers include "imageType" ("CT 
                        SCAN" or "MR SCAN"), "seriesDescription", "scanType", "scanNum", "scanDate" ("first" or "last") and "assocStructure" (list of structure names or "none"). Derived images (filtered/registered) generated using this pipeline can be selected by setting the "filtered" or "warped" flags (default: 0 (off)). For further details, see [getScanNumFromIdentifiers.m](https://github.com/cerr/CERR/blob/master/CERR_core/DLSegmentationTraining/getScanNumFromIdentifiers.m)
          <blockquote>***Syntax**:   
          "identifier":{"identifier_name": "value",  "warped" : 1,  "filtered" : 1}"*</blockquote>      
        
   **Optional sub-fields** containing parameters for image pre-processing (***"filter"***, ***"register"***, ***"resample"***, ***"crop"***, ***"resize"***, ***"view"***, and 
 ***"channels"***) are described below.
   
1. ***structList***    : List of structures of interest. Corresponding masks are exported for training.  
2. ***dataSplit***     : This field is used to randomly split data into training, validation, and testing sets following user-specified proportions. Default: [0 0] (testing split of 100% is assumed).  


## Optional settings

### For pre-processing 
The following optional parameters are used to specify pre-processing operations applicable to the input scans.

- <ins>**Settings applied across input scans**</ins>:

1. ***filter*** : Dictionary specifying "imageType" (any of the [supported](https://github.com/cerr/CERR/wiki/Texture-calculation) image filters) along with required parameters.

2. ***register*** : Dictionary of parameters for image registration. Required sub-fields include:`baseScan`, `movingScan`, (registration) `tool`, and`method`. `inputCmdFile` and `copyStr` may also be specified. Base and moving scans are specified through supported identifiers, with the optional addition of a binary `filtered` flag (default:0) if using the result of the previous "filter" stage. 

    * *baseScan*: Dictionary specifying "identifier" and (optional) "filtered" flag.          
    * *movingScan*: Dictionary specifying "identifier" and (optional) "filtered" flag.                         
    * *tool*: Define registration tool: "plastimatch","elastix","ants", or "custom"
    * *method*: "align center", "rigid", "bspline", "demons plastimatch"
    * *inputCmdFile*: Path to text file containing registration commands. 
    * *copyStr*: List of structures to deform from moving to base scan frame of reference.  
          <blockquote>***Example**:   
          "register" : {"baseScan": {"identifier":{"name":"value", "filtered":1}},  
          "movingScan":{"identifier":{"name":"value", "filtered":0}},  
          "tool": "plastimatch",  
          "method": "rigid",  
          "inputCmdFile":"[plastimatch_command/plm_reg_settings_with_starting_transform.txt](https://github.com/cerr/CERR/blob/master/CERR_core/ImageRegistration/plastimatch_command/plm_reg_settings_with_starting_transform.txt)",     
          "copyStr":["Str1","Str2"]}*</blockquote>  
   
- <ins>**Settings for individual input scans**</ins>:  

1. ***required*** : Indicate if scan volume is strictly required ("yes" by default) or optional ("no"). 
2. ***view*** : List of output image orientations. Supported options: "axial" (default), "sagittal", "coronal" or combination.  
                    *E.g.* Single view:  "view" : ["axial"],  
                           Multi-view: "view" = ["axial","sagittal"],
3. ***resample***      : Dictionary of resampling parameters with fields:  
    * *resolutionXCm, resolutionYcm, resolutionZCm*: Voxel dimensions in cm.  
    * *method*  : Supported methods include "sinc", "linear", "cubic", "spline", "makima", "nearest", and "none". (default). 

4. ***crop*** : Dictionary of parameters for cropping. Valid fields include "method", "params", and "operator".
    * *method*: Valid cropping method (see table). May contain a list of supported methods, which are applied sequentially.                              
    * *params*: Dictionary of parameters required for selected cropping method.  
    * *operator*: Supported values for chaining cropping methods are "" (empty/none), "union" and "intersection".  
    
    For descriptions and examples of the cropping methods listed below, see section on [pre-processing methods](https://github.com/cerr/CERR/wiki/Image-preprocessing-for-deep-learning-based-segmentation). For further details, see [getMaskForModelConfig.m](https://github.com/cerr/CERR/blob/master/CERR_core/DLSegmentationTraining/getMaskForModelConfig.m).

 | Method | Parameters | Usage |
 |---------|----------|----------|
 `crop_fixed_amt` | `margins` | ` "margins" : [rowStart,rowEnd,colStart,colEnd,slcStart,slcEnd]`
 `crop_to_bounding_box` OR `crop_to_bounding_box_2d` | `label` | `"label" : L (numeric)`|
 `crop_to_st` OR `crop_to_str_2d`| `structureName` | `"structureName" : "str1"`|
 `crop_around_center` | `margins` | `"margins": [numRows,numCols]` |
 `crop_around_structure_center` | `structureName`,`margins` | `"structureName" : "str1"`, </br> `"margins": [numRows,numCols]` </br> |
 `crop_pt_outline` OR `crop_pt_outline_2d` | Required: `outlineThreshold`, `structureName`</br> | `"outlineThreshold": N` (HU),<br> `"structureName": "outlineStrName"`c |
 `crop_sup_inf` | - | - |
 `custom method (specify function name)` | - | - |
 `none` | - | - |  
  
To save the ROI mask(s) returned by the selected cropping method(s) to planC (including auto-generated patient outline), include the 
          following under "params":
<blockquote>

          "saveStrToPlanCFlag": 1,  
          "outStrName": "roi_out" 
</blockquote>

5. ***resize*** : Dictionary of parameters for resizing with fields:
    * *methods*: Supported methods include "pad2d", "pad3d", "bilinear", "bicubic", "sinc" and "none" (default).
    * *size* : Output dimensions [numRows, numCols]

6. ***channels*** : Dictionary of parameters for populating image channels. 
    For each channel, the following fields may be specified:
    * ***imageType***: Valid options include "original" (default) or any of the [supported](https://github.com/cerr/CERR/wiki/Texture-calculation) image filters along with required parameters.
    * ***slice*** : Supported options include "current", "current-n" for the 'n'th slice above the current slice, and "current+n", for the 'n'th slice below the current slice.  
          <blockquote>***Syntax**:   
          "channels":{"imageType": validType, "slice": validSlice}*</blockquote>
  
    Optional input:
    * ***"intensityOutsideMask***: Replace intensities outside the region of interest (structure used in cropping) with user-specified value. E.g.: "intensityOutsideMask" : {"val": 0},

### For data export 
     
1. ***modelInputFormat, modelOutputFormat*** : Data formats input to & output by the segmentation model. Supported options: "NRRD","NIFTI","H5"(default).  

2. ***exportedFilePrefix*** : Prefix for exported H5 file names. Default: "inputFileName".  

3. ***passedScanDim*** : May be "2D" (one H5 file per scan slice) or "3D" (one NIfTI/NRRD/H5 file per scan volume).  
     *Note*: (1) passedScanDim is assumed to be "3D" for NIfTI or NRRD model I/O formats.   
             (2)  If multiple channels are specified, passedScanDim must be "2D". This produces one 3D (multi-channel) H5 file per slice.

## Output settings

Optional fields for inference only:

1. ***strNameToLabelMap***: May be either (a) dictionary of output structure names and corresponding numeric labels returned by the segmentation model. Required dictionary fields are: "structureName" and "value". or (b) Name of JSON file containing the structure name-to-label dictionary, generated by the segmentation wrapper.  
          <blockquote>***Syntax**:   
          (a) "strNameToLabelMap":[{"structureName" : "structName1", "value" : 1}, 
                                   {"structureName" : "structName2", "value" : 2}]"    
          (b) "strNameToLabelMap": "labelMapFileName.json"*</blockquote>
 

2. ***postProc***: List of parameter dictionaries (one per structure) for post-processing segmentations returned by DL models.      
          <blockquote>***Syntax**:   
          "postProc" : {"Struct1": [{"method": "method1", params" : {"param1": val1}}],   
                        "Struct2": [{"method": "method2", params" : {"param2": val2}}]}*</blockquote>  

   Supported methods and associated parameters are listed in the table below.  

| Method | Parameters | Description | Usage |
|--------|--------|------------------|--------|
 `getLargestConnComps` | `numCC ` | Returns 'numCC' largest connected components in structure mask.| ` "numCC" : n (numeric)`
 `getLargestOverlappingComp` | `roiName` |Returns largest connected component that overlaps with selected ROI.| `"roiName" : "str1"`|
 `getSegInROI`| `roiName` |Returns intersection of auto-segmented structure with selected ROI.| `"roiName" : "str1"`|
 `removeBackgroundFP` | `threshold` |Removes false positive detections outside the patient's outline. "threshold" (HU) is the intensity used to separate background (air) voxels.| `"threshold ": -400` |  
  
Additionally, custom post-processing can be applied by specifying the corresponding function name and parameters through the "method" and "params" fields, respectively. Custom functions should follow the signature `[outputMask3M, planC] = func_name(strNum,paramS,planC)`.  

***Example***:     
             "postProc" : {"LungNodule": [{"method": "getLargestConnComps", "params" : {"numCC": 1}}]}  

2. ***inputStrNameToLabelMap*** : For models requiring input label maps, structure names, associated scan identifiers and labels are specified.
         <blockquote>***Syntax**:   
     "inputStrNameToLabelMap" :[{ "structureName" : "Str1", "value" : 1, "assocScanIdentifier": { "scan_identifier" : "value" }},  
                                {"structureName": "Str2","value": 2, "assocScanIdentifier":{"scan_identifier":"value"}}]*</blockquote>    


## Configuration files for pre-trained models
For additional examples, see [segmentation model configurations](https://github.com/cerr/CERR/tree/master/CERR_core/ModelImplementationLibrary/SegmentationModels/ModelConfigurations).