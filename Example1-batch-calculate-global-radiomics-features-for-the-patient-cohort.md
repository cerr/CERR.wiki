## Calculate global radiomics features

1. Import DICOM to CERR


   [Here](https://github.com/cerr/CERR/wiki/Importing-to-CERR) are detailed steps that show how to import DICOM to CERR


2. Quality assure files for structure names
CERR GUI has a tool to rename structures.
   * Open the imported patient in CERR Viewer.
   * Type "rename" in the command text box as shown.
   * This opens up a new window where the existing structures can be renamed.

3. Update the JSON radiomics settings file


4. Batch extract radiomics features and save the output to file
   Example to batch calculate global radiomics features for the patient cohort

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
