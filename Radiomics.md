## Introduction
Radiomics involves extracting scalar features from an image within the region of interest (anaotmical structure). This typically involves accumulating contributions from all the voxels within the region of interest; for example the mean of intensities from all the voxels. The radiomics features can be calculated for the original or the [texture](https://github.com/cerr/CERR/wiki/Texture-calculation) (or pre-processed) images. The image feature definitions follow [IBSI standardization](https://ibsi.readthedocs.io/en/latest/03_Image_features.html).

## Features
* [First order (intensity)](https://github.com/cerr/CERR/wiki/First-order-statistics)
* [Peak and valley](https://github.com/cerr/CERR/wiki/Peak-and-valley-features)
* [Shape](https://github.com/cerr/CERR/wiki/Shape-features)
* [Intensity Volume Histogram (IVH)](https://github.com/cerr/CERR/wiki/Intensity-volume-histogram-(IVH)-features)
* [Higher order (texture)](https://github.com/cerr/CERR/wiki/Higher-order-radiomics-features)

## Use cases
### Extracting radiomics for a single image and ROI:  
`calcGlobalRadiomicsFeatures` is the wrapper function for extracting scalar Radiomics features. It requires the follownig input parameters:
  * scanNum: The index of the scan or the texture map (stored as pseudo scan).  
  * structNum: The index of the structure number (as in `planC{indexS.structures}`).  
  * paramS: [The parameters used for feature calculation](https://github.com/adityaapte/CERR/wiki/Global-radiomics-feature-calculation-parameters). 
  * planC: CERR's planC object. Can be accessed by `global planC` or by loading the CERR file in GNU Octave or Matlab. 

The following demonstrates calling `calcGlobalRadiomicsFeatures` for feature calculation.
```` matlab
paramFileName = fullfile(getCERRPath,'ModelImplementationLibrary',...
    'RadiomicsModels','Settings','paramsForCtRadiomics.json');
planCFile = fullfile(getCERRPath,'..','Unit_Testing','data_for_cerr_tests',...
    'CERR_plans','head_neck_ex1_20may03.mat.bz2');
strName = 'Target 1';

% Load planC
planC = loadPlanC(planCFile,tempdir);
planC = updatePlanFields(planC);
planC = quality_assure_planC(planCFile, planC);

% Obtain settings
paramS = getRadiomicsParamTemplate(paramFileName);

% Find matching structure index in planC
indexS = planC{end};
strC = {planC{indexS.structures}.structureName};
structNum = getMatchingIndex(strName,strC,'exact');
scanNum = getStructureAssociatedScan(structNum,planC);

% Call feature calculator
featS = calcGlobalRadiomicsFeatures(scanNum, structNum, paramS, planC);

% Write to CSV
csvFile = 'test_radiomics_features.csv';
writeFeaturesToCSV(featS,csvFile,{'test'})

````
### Extracting radiomics for a patient cohort: 
[This](https://github.com/cerr/CERR/wiki/Extracting-radiomics-features-for-a-patient-cohort) example demonstrates the use of `batchExtractRadiomics` wrapper function to extract radiomics features for a patient cohort. The anatomical structure for which features are extracted must be consistently named across the entire cohort and defined in the extraction settings file.

### Obtaining scan intensities for the patient cohort: 
It is often useful to extract image intensities within the ROI to set the optimal number of discretization levels for feature calculation. [This](https://github.com/cerr/CERR/wiki/example-to-obtain-scan-values-within-an-roi-for-the-patient-cohort) example demonstrates obtaining the scan values from each and every voxel within the region of interest for the cohort of patients. 

## Signatures
CERR provides access to features used in published radiomics signatures. This facilitates their validation on user-collected datasets. For example, the following code computes the features used in [Aerts et al](https://www.nature.com/articles/ncomms5006)'s radiomics signature:
```` matlab
% Structure index
structNum = 1;

% Access the planC object
global planC

% Calculate the signature features
featureS = getNcomms5006Feature(structNum,planC)
````

## Benchmarking radiomics calculation
CERR's radiomics implementation is benchmarked with [IBSI](https://github.com/cerr/CERR/wiki/Benchmarking-CERR-Radiomics-with-other-software), [ITK](https://github.com/cerr/CERR/wiki/Radiomics-test-suite) and [Pyradiomics](https://github.com/cerr/CERR/wiki/Comparison-with-Pyradiomics).


## Citing CERR radiomics:  
Apte AP, Iyer A, Crispin-Ortuzar M, Pandya R, V.van Dijk L, Spezi E, Thor M, Um H, Veeraraghavan H, Oh JH, Shukla-Dave A, Deasy JO (2018). Technical Note: Extension of CERR for computational radiomics: a comprehensive MATLAB platform for reproducible radiomics research, Med. Phys., 45 (8), pp. 3713–3720, August 2018. PMID: 29896896
