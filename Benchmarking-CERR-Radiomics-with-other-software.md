# Comparing CERR's radiomic computations against IBSI benchmarks 

## IBSI 1
The [IBSI 1](https://theibsi.github.io/ibsi1/) initiative established a standardized workflow and reference values to calibrate various software implementations of commonly-used radiomic features. We provide a test script to compare features computed using CERR against IBSI benchmarks.

* **Dataset** : The reference Lung CT phantom made available by IBSI 1 are [distributed](https://github.com/cerr/CERR/tree/master/Unit_Testing/data_for_cerr_tests/IBSI1_CT_phantom) with CERR. 

* **Settings**: JSON-format files [IBSIconfigC_avg](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/IBSIconfigC_avg.json) and [IBSIconfigC_merge](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/IBSIconfigC_merge.json) with settings for feature extraction following [IBSI configuration C](https://ibsi.readthedocs.io/en/latest/05_Reference_data_sets.html#configuration-c) are provided. 

The following returns feature values computed using CERR, corresponding IBSI benchmark values, and the percentage difference from the benchmark computed on the reference dataset for configuration 'C'.

```
[cerrFeatS,IBSIfeatS,pctDiffS] = compareRadiomicsWithIBSIOrigImgWithInterp;
```

 ### Comparing Pyradiomics computations against IBSI 1 benchmarks 

* **Settings**: YAML format files [pyRadConfigC_avg.yaml](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/pyRadConfigC_avg.yaml) and [pyRadConfigC_merge.yaml](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/pyRadConfigC_merge.yaml) matching IBSI configuration C are provided. 

The following returns percentage differences in feature values computed using Pyradiomics from the IBSI benchmark values computed on the reference dataset for configuration 'C'.

``` matlab
diffPyRadS = comparePyradWithIBSIOrigImgWithInterp;
```

## IBSI 2
The [IBSI 2](https://theibsi.github.io/ibsi2/) initiative aims to standardize the implementation of commonly-used convolutional image filters.

### Phase-1
* **Dataset** : Synthetic phantoms distributed by the IBSI were imported to [CERR archives](https://github.com/cerr/CERR/tree/master/Unit_Testing/data_for_cerr_tests/IBSI2_synthetic_phantoms)

* **Settings**: JSON-format [files](https://github.com/cerr/CERR/tree/master/Unit_Testing/settings_for_comparisons)(IBSI2-1ID*.json) with settings for pre-processing filters matching IBSI2 [phase 1](https://arxiv.org/pdf/2006.05470.pdf) specifications are provided.

* **Unit testing**: `testConvolutionalFilters.m` compares filter responses as currently implemented in CERR with those submitted to IBSI2 phase-1 to ensure continued compliance.

### Phase-2
* **Dataset** : A CT phantom distributed by the IBSI was imported to [CERR](https://github.com/cerr/CERR/tree/master/Unit_Testing/data_for_cerr_tests/IBSI2_CT_phantom/)  

* **Settings**: JSON-format [files](https://github.com/cerr/CERR/tree/master/Unit_Testing/settings_for_comparisons)(IBSI2-2ID*.json) with settings for  feature extraction following the IBSI2 [phase 2](https://arxiv.org/pdf/2006.05470.pdf) specifications are provided. 

* **Unit testing**: `testIBSI2Features.m` compares feature extraction as currently implemented in CERR with those [submitted](https://github.com/cerr/CERR/tree/testing/Unit_Testing/data_for_cerr_tests/IBSI2_CT_phantom/IBSIphase2-2_CERR_features.csv) to IBSI2 phase-2 to ensure continued compliance.

### Phase-3
* **Settings**: JSON-format [files](https://github.com/cerr/CERR/tree/master/Unit_Testing/settings_for_comparisons)(IBSI2-3ID*.json) with settings for  feature extraction following the IBSI2 [phase 3](https://arxiv.org/pdf/2006.05470.pdf) specifications are provided. 


## CERR radiomics vs. PyRadiomics
Sample tests for comparing radiomics calculations between CERR and Pyradiomics are detailed in [Comparison with Pyradiomics](https://github.com/cerr/CERR/wiki/Comparison-with-Pyradiomics).