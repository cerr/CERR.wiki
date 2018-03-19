## Introduction
Radiomics features refers to reducing the image within the region of interest (anaotmical structure) to features. This typically involves accumulating contributions from all the voxels within the region of interest; for example the mean of intensities from all the voxels. The radiomics features can be calculated for the original or the [texture](https://github.com/cerr/CERR/wiki/Texture-calculation) images.

## Feature definitions
The features are coded as defined by the [Image Biomarker Standardization Initiative (IBSI)](https://arxiv.org/pdf/1612.07003.pdf).  

## Types of Global Radiomics features:
* [First order (intensity)](https://github.com/cerr/CERR/wiki/First-order-statistics)
* [Peak and valley](https://github.com/cerr/CERR/wiki/Peak-and-valley-features)
* [Shape](https://github.com/cerr/CERR/wiki/Shape-features)
* [Intensity Volume Histogram (IVH)](https://github.com/cerr/CERR/wiki/Intensity-volume-histogram-(IVH)-features)
* [Higher order (texture)](https://github.com/cerr/CERR/wiki/Higher-order-radiomics-features)

   The higher order features can be calculated in 2 and 3 dimensional setting. The 2-d calculation might be preferred if the in-plane resolution differs a lot from the slice thickness. For the 2-d calculation, only 2-d neighborhood and/or directionality is considered; whereas 3-d neighborhood and/or directionality is used for the 3-d calculation of higher order matrices (for example GLCM, RLM, NGTDM etc.). These matrices are then reduced into scalar features. This corresponds to the workflow depicted in figures 2.2 (d) and (e) in the [IBSI](https://arxiv.org/pdf/1612.07003.pdf) document. Note that the Gray Level Co-occurrence Matrix (GLCM) and Gray Level Run Length Matrix (GLRLM) based features can be computed in two ways: (i) computing the scalar feature/s separately for each directional offset and then taking the mean/max/std. etc. (ii) adding contributions from all the directional offsets into a GLCM/GLRLM and then computing the scalar feature/s.
  * [Gray Level Co-occurrence Matrix (GLCM)](https://github.com/cerr/CERR/wiki/GLCM_global_features)
  * [Gray Level Run Length Matrix (GLRLM)](https://github.com/cerr/CERR/wiki/GLRLM_global_features)
  * [Gray Level Size Zone Matrix (GLSZM)](https://github.com/cerr/CERR/wiki/GLSZM_global_features)
  * [Neighborhood Gray Tone Difference Matrix (NGTDM)](https://github.com/cerr/CERR/wiki/NGTDM_global_features)
  * [Neighborhood Gray Level Dependence Matrix (NGLDM)](https://github.com/cerr/CERR/wiki/NGLDM_global_features)

## Wrapper function for feature calculation
`calcGlobalRadiomicsFeatures` is the wrapper function for calculating all types of global Radiomics features. It requires the follownig input parameters
  * scanNum: The index of the scan or the texture map (stored as pseudo scan).  
  * structNum: The index of the structure number (as in planC{indexS.structures}).  
  * paramS: [The parameters used for feature calculation](https://github.com/adityaapte/CERR/wiki/Global-radiomics-feature-calculation-parameters). 
  * planC: CERR's planC object. Can be accessed by `global planC` or by loading the CERR file in Matlab.  

## Examples
* [Obtain scan values within an ROI for the patient cohort](https://github.com/adityaapte/CERR/wiki/example-to-obtain-scan-values-within-an-roi-for-the-patient-cohort): This is an example to obtain the scan values from each and every voxel within the region of interest for the cohort of patients. This can be useful to determine the optimal number of discretization levels required for feature calculation.
* [Batch calculate Global Radiomics features](https://github.com/adityaapte/CERR/wiki/Example1-batch-calculate-global-radiomics-features-for-the-patient-cohort): This is an example to calculate global radiomics for a cohort of patients. It assumes that the anatomical structure is consistently named across the entire cohort.
* [Convert the output of calcGlobalRadiomicsFeatures.m to an analyzable matrix](https://github.com/adityaapte/CERR/wiki/Convert-the-output-of-calcGlobalRadiomicsFeatures.m-to-analyzable-matrix-format): The `calcGlobalRadiomicsFeatures.m` wrapper outputs the features as a Matlab structure array. This example shows how to convert this output to a matrix suitable for statistical analysis.
