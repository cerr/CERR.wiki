Several [sample scripts](https://github.com/cerr/CERR/tree/master/Unit_Testing/tests_for_cerr) are provided to compare radiomics calculations between CERR and Pyradiomics. Corresponding configurations are located in the [settings_for_comparisons](https://github.com/cerr/CERR/tree/master/Unit_Testing/settings_for_comparisons) directory. The [IBSI Lung Phantom](https://github.com/cerr/CERR/tree/master/Unit_Testing/data_for_cerr_tests/IBSI1_CT_phantom) is used in the following examples.

##  1. Radiomics feature calculation using CERR vs. Pyradiomics.

### A. Using the original image
* **Sample settings** : CERR : cerrOrigNoInterp.json    |   Pyradiomics: pyOrigNoInterp.yaml
* **Running the comparison** 
```matlab
[cerrFeatS,pyFeatS] = compareRadiomicsWithPyradOriginalImgNoInterp;
```
### B. Using filtered images

* **Sample settings**: CERR : cerrWaveletNoInterp.json    |   Pyradiomics: pyWaveletNoInterp.yaml
* **Running the comparison**
```matlab
% Compare features from image filtered using 'coif1' wavelet('HHH' decomposition)
[cerrFeatS,pyFeatS] = compareRadiomicsWithPyradWaveletImgNoInterp;
```
Wrapper function pyFeatureExtraction.py is used to extract features using Pyradiomics. Computed features are stored in  matlab structures, accessible using:

``` matlab
%E.g. Retrieve values for 'entropy' feature computed on the original image
imageType = 'Original';
featureClass = 'firstOrderS';
featureName = 'entropy' ;
pyFeatVal = pyFeatS.(imageType).(featureClass).(featureName);
cerrFeatVal = cerrFeatS.(imageType).(featureClass).(featureName);
```


## 2. Comparing against IBSI benchmarks


### A. [CERR radiomics](https://github.com/cerr/CERR/wiki/Comparison-with-IBSI-benchmark)
```
[cerrFeatS,IBSIfeatS,pctDiffS] = compareRadiomicsWithIBSIOrigImgWithInterp;
```

### B. Pyradiomics
```
diffPyRadS = comparePyradWithIBSIOrigImgWithInterp;
```

## 3. Image pre-processing using CERR vs. Pyradiomics

A sample script to compare LoG and wavelet filters is provided. The wrapper function 'pyProcessImage' is used for pre-processing using pyradiomics.

```matlab
% Comparing pre-processing using (1) LoG filter with sigma = 3.0mm, 4.0mm  (2) 'Coif1' wavelet filter 
[pyFiltS,cerrFiltS] = comparePyradFilters;

```