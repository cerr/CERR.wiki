## Calculate global radiomics features

1. [Import DICOM to CERR](https://github.com/cerr/CERR/wiki/Importing-to-CERR) 

2. Quality assure files for structure names
CERR GUI has a tool to rename structures.
   * Open the imported patient in CERR Viewer.
   * Type "rename" in the command text box as shown.
   * This opens up a new window where the existing structures can be renamed.

3. Define extraction settings via JSON.  
   Sample JSON files with [basic](https://github.com/cerr/CERR/blob/master/CERR_core/PlanMetrics/heterogenity_metrics/paramsForCtRadiomics.json) and [advanced](https://github.com/cerr/CERR/blob/master/CERR_core/PlanMetrics/heterogenity_metrics/sample_radiomics_extraction_settings.json) extraction settings provided with CERR can be modified by the user as required. 

4. Calculate radiomics features. 

Here is sample code to batch calculate global radiomics features for a patient cohort:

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
