[Sample scripts](https://github.com/cerr/CERR/tree/master/Unit_Testing/tests_for_cerr) are provided to compare radiomics calculations between CERR and Pyradiomics.  

Associated configuration files (`JSON` format for CERR and `YAML` for Pyradiomics) are [distributed](https://github.com/cerr/CERR/tree/master/Unit_Testing/settings_for_comparisons) with CERR. 

The following examples use a Lung CT Phantom provided by the [IBSI](https://github.com/cerr/CERR/tree/master/Unit_Testing/data_for_cerr_tests/IBSI1_CT_phantom) to compare the two implementations.

##  1. Scalar radiomic feature calculation using CERR vs. Pyradiomics.

### A. Using the original image
* **Sample settings** : CERR : cerrOrigNoInterp.json    |   Pyradiomics: pyOrigNoInterp.yaml
* **Running the comparison** 
```matlab
[cerrFeatS,pyFeatS] = compareRadiomicsWithPyradOriginalImgNoInterp;
```
### B. On filtered images

* **Sample settings**: CERR : cerrWaveletNoInterp.json    |   Pyradiomics: pyWaveletNoInterp.yaml
* **Running the comparison**
```matlab
% Compare features from image filtered using 'coif1' wavelet('HHH' decomposition)
[cerrFeatS,pyFeatS] = compareRadiomicsWithPyradWaveletImgNoInterp;
```
The wrapper function `pyFeatureExtraction.py` enables feature extraction using Pyradiomics. Results are stored as MATLAB structures, accessible as shown below:

``` matlab
%E.g. Retrieve values for 'entropy' feature computed on the original image
imageType = 'Original';
featureClass = 'firstOrderS';
featureName = 'entropy' ;
pyFeatVal = pyFeatS.(imageType).(featureClass).(featureName);
cerrFeatVal = cerrFeatS.(imageType).(featureClass).(featureName);
```

## 2. Image pre-processing using CERR vs. Pyradiomics

A sample script for comparing LoG and Wavelet filters is provided. The wrapper function `pyProcessImage.m` handles pre-processing using Pyradiomics.

```matlab
% Comparing pre-processing using (1) LoG filter with sigma = 3.0mm, 4.0mm  (2) 'Coif1' wavelet filter 
[pyFiltS,cerrFiltS] = comparePyradFilters;
```

## 3. Comparing against IBSI benchmarks
Sample scripts for comparing CERR radiomics and Pyradiomics calculations against IBSI benchmarks are detailed in 
[Benchmarking CERR Radiomics with other software](https://github.com/cerr/CERR/wiki/Benchmarking-CERR-Radiomics-with-other-software).