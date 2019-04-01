## Introduction
Radiomics involves reducing the image within the region of interest (anaotmical structure) to scalar features. This typically involves accumulating contributions from all the voxels within the region of interest; for example the mean of intensities from all the voxels. The radiomics features can be calculated for the original or the [texture](https://github.com/cerr/CERR/wiki/Texture-calculation) (or pre-processed) images.

## Features
* [First order (intensity)](https://github.com/cerr/CERR/wiki/First-order-statistics)
* [Peak and valley](https://github.com/cerr/CERR/wiki/Peak-and-valley-features)
* [Shape](https://github.com/cerr/CERR/wiki/Shape-features)
* [Intensity Volume Histogram (IVH)](https://github.com/cerr/CERR/wiki/Intensity-volume-histogram-(IVH)-features)
* [Higher order (texture)](https://github.com/cerr/CERR/wiki/Higher-order-radiomics-features)

## Signatures
Feature calculation used to generate various radiomics signatures is provided. For example, the following code computes the features used in [Aerts et al](https://www.nature.com/articles/ncomms5006)'s  radiomics signature:
```` matlab
% Structure index
structNum = 1;

% Access the planC object
global planC

% Calculate the signature features
featureS = getNcomms5006Feature(structNum,planC)
````

## Inter-software test suite
The [radiomics test suite](https://github.com/adityaapte/CERR/wiki/Radiomics-test-suite) tests CERR's radiomics feature calculation with open-source software [ITK](https://itk.org/) and  [pyradiomics](https://github.com/Radiomics/pyradiomics). Tests are provided for scalar features as well as pre-processing filters such as Wavelet and Laplacian Of Gaussian.

## Examples
#### [Wrapper function for radiomics calculation](https://github.com/adityaapte/CERR/wiki/example-wrapper_function_for_radiomics_calculation): This is an example to demonstrate using the `calcGlobalRadiomicsFeatures` wrapper function to extract radiomics features.
`calcGlobalRadiomicsFeatures` is the wrapper function for calculating all types of global Radiomics features. It requires the follownig input parameters:
  * scanNum: The index of the scan or the texture map (stored as pseudo scan).  
  * structNum: The index of the structure number (as in planC{indexS.structures}).  
  * paramS: [The parameters used for feature calculation](https://github.com/adityaapte/CERR/wiki/Global-radiomics-feature-calculation-parameters). 
  * planC: CERR's planC object. Can be accessed by `global planC` or by loading the CERR file in Matlab.
```` matlab
paramFileName = 'path/to/json/file/containing/radiomics_settings.json';
paramS = getRadiomicsParamTemplate(paramFileName);
global planC
indexS = planC{end};
strC = {planC{indexS.structures}.structureName};
structNum = getMatchingIndex(paramS.structuresC{1},strC,'exact');
scanNum = getStructureAssociatedScan(structNum,planC);
featS = calcGlobalRadiomicsFeatures(scanNum, structNum, paramS, planC);
````
#### [Obtain scan values within an ROI for the patient cohort](https://github.com/adityaapte/CERR/wiki/example-to-obtain-scan-values-within-an-roi-for-the-patient-cohort): This is an example to obtain the scan values from each and every voxel within the region of interest for the cohort of patients. This can be useful to determine the optimal number of discretization levels required for feature calculation.
#### [Batch calculate Global Radiomics features](https://github.com/adityaapte/CERR/wiki/Example1-batch-calculate-global-radiomics-features-for-the-patient-cohort): This is an example to calculate global radiomics for a cohort of patients. It assumes that the anatomical structure is consistently named across the entire cohort.

## Citing CERR radiomics:  
Apte AP, Iyer A, Crispin-Ortuzar M, Pandya R, V.van Dijk L, Spezi E, Thor M, Um H, Veeraraghavan H, Oh JH, Shukla-Dave A, Deasy JO (2018). Technical Note: Extension of CERR for computational radiomics: a comprehensive MATLAB platform for reproducible radiomics research, Med. Phys., 45 (8), pp. 3713–3720, August 2018. PMID: 29896896
