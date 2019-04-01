## Example to batch calculate global radiomics features for the patient cohort

````matlab
% Directory containing CERR files
dirName = 'path/to/dir/containing/cerr/files';

% .json file containing radiomics settings 
% including the names of structures to extract radiomics
paramFileName = 'path/to/file/containing/settings/radiomics_settings.json';

% Call batch feature calculator
featureS = batchExtractRadiomics(dirName,paramFileName);

% Convert featureS structure to the analyzable matrix
[featureM,allFieldC] = featureStructToMat(featureS);
````
