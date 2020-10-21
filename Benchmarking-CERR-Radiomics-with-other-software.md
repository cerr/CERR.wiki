# Comparing CERR's radiomic computations against IBSI benchmarks 

## IBSI 1
The [IBSI 1](https://theibsi.github.io/ibsi1/) initiative established a standardized workflow and reference values to calibrate various software implementations for radiomic computation. A test script is distributed with CERR to compare our calculations against the benchmarks provided by the IBSI.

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
The [IBSI 2](https://theibsi.github.io/ibsi2/) initiative aims to standardize the implementation of commonly-used image pre-processing filters.

* **Dataset** : Synthetic phantoms made available by IBSI 2 are [distributed](https://github.com/cerr/CERR/tree/master/Unit_Testing/data_for_cerr_tests/IBSI2_synthetic_phantoms) with CERR. 

* **Settings**: JSON-format [files](https://github.com/cerr/CERR/tree/master/Unit_Testing/settings_for_comparisons)(IBSI2ID*.json) with settings for pre-processing filters matching [IBSI specifications](https://arxiv.org/pdf/2006.05470.pdf) are provided. 

## CERR radiomics vs. PyRadiomics
Sample tests for comparing radiomics calculations between CERR and Pyradiomics are detailed in [Comparison with Pyradiomics](https://github.com/cerr/CERR/wiki/Comparison-with-Pyradiomics).