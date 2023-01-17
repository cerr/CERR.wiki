## Calculate global radiomics features.

**1.** [Import DICOM to CERR](https://github.com/cerr/CERR/wiki/Importing-to-CERR) 

**2.** Ensure uniform structure names across the cohort.

   CERR GUI has a tool to rename structures.
   * Open the imported patient in CERR Viewer.
   * Type "rename" in the command text box as shown.
   * This opens up a new window where the existing structures can be renamed.

**3.** Define extraction settings via JSON.  
   * Sample JSON files with [basic](https://github.com/cerr/CERR/blob/master/CERR_core/PlanMetrics/heterogenity_metrics/paramsForCtRadiomics.json) and [advanced](https://github.com/cerr/CERR/blob/master/CERR_core/PlanMetrics/heterogenity_metrics/sample_radiomics_extraction_settings.json) extraction settings are provided with CERR and can be modified by the user as required.  
  * A comprehensive list of available settings for each radiomic feature class, along with descriptions, is available [here](https://github.com/cerr/CERR/wiki/Global-radiomics-feature-calculation-parameters).  
  
**4.** CERR allows for calculation of radiomics features from derived images. Sample JSON settings for the [supported](https://github.com/cerr/CERR/wiki/Texture-calculation) derived image types  are provided below:  

  * Original image 
    ```json
    "imageType": {
  	            "Original": {}
                 }
     ```

  * Haralick cooccurance
    ```json
    "imageType": {
		    "HaralickCooccurance": {
				          "Type": "All",
                                      "Directionality": 2,
					  "NumLevels": 128,
					  "PatchSize": [2, 2, 0]
			                   }
	         }
      ```

  * Law's Textures

    ```json
    "imageType": {
               "LawsConvolution": {
				       "Direction": "2d",
                                   "Type" : 3
			          }
                 }  
     ```
 
  * Wavelets (requires Matlab's Wavelet toolbox)

    ```json    

    "imageType": {
		  "Wavelets": {
				"Wavelets": "Haar",
				"Index": "",
				"Direction": "HLH"
			      }

	         }
     ```

  * Gabor

    ```json
    "imageType":  {
		  "Gabor": {
				    "Radius": 2,
                                "Sigma" : 3,
                                "AspectRatio": 1,
                                "Orientation": 45,
                                "Wavlength": 1.5
			  }
	           }
     ```

  * Laplacian of Gaussian

    ```json
    "imageType": {
		  "LoG": {
		              "Sigma_mm": 2,
                          "VoxelSize_mm" : [2, 2, 2]
			  }
	          }
    ```

  * CoLlage (not standardized in IBSI)

    ```json
    "imageType": {
		  "CoLlage": {
				"Dimension": "2d",
                            "Dominant_Dir_Radius": [3, 3, 0],
				"Cooccur_Radius": [3, 3, 0],
                            "Number_Gray_Levels": 64
			  }
	          }
    ```

**5.** Calculate radiomics features. 


## Sample code to batch-calculate global radiomics features for a patient cohort  

  ````matlab
  % Directory containing CERR files
  dirName = 'path/to/dir/containing/cerr/files';

  % .json file containing radiomics settings 
  % including the names of structures to extract radiomics
  paramFileName = 'path/to/file/containing/settings/radiomics_settings.json';

% Excel file path to save features(Optional)
outXlsFile = 'path/to/xls/file';

% Call batch feature calculator
featureS = batchExtractRadiomics(dirName,paramFileName,outXlsFile);

````

