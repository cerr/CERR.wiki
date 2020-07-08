## Comparing CERR's radiomics implementation against IBSI benchmarks 

A test script is provided to compare CERR's radiomics calculation against the benchmarks provided by the [IBSI](https://ibsi.readthedocs.io/en/latest/index.html). 

* **Dataset** : The reference Lung CT phantom made available by the IBSI are [distributed](https://github.com/cerr/CERR/tree/master/Unit_Testing/data_for_cerr_tests/IBSI1_CT_phantom) with CERR. 

* **Settings**: JSON-format files [IBSIconfigC_avg](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/IBSIconfigC_avg.json) and [IBSIconfigC_merge](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/IBSIconfigC_merge.json) with settings for feature extraction following [IBSI configuration C](https://ibsi.readthedocs.io/en/latest/05_Reference_data_sets.html#configuration-c) are provided. 

The following returns feature values computed using CERR, corresponding IBSI benchmark values, and the percentage difference from the benchmark computed on the reference dataset for configuration 'C'.

```
[cerrFeatS,IBSIfeatS,pctDiffS] = compareRadiomicsWithIBSIOrigImgWithInterp;
```

## Comparing Pyradiomics implementation against IBSI benchmarks 

* **Settings**: YAML format files [pyRadConfigC_avg.yaml](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/pyRadConfigC_avg.yaml) and [pyRadConfigC_merge.yaml](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/pyRadConfigC_merge.yaml) matching IBSI configuration C are provided. 

The following returns percentage differences in feature values computed using Pyradiomics frpm the IBSI benchmark values computed on the reference dataset for configuration 'C'.

``` matlab
diffPyRadS = comparePyradWithIBSIOrigImgWithInterp;
```

## Comparing CERR vs. PyRadiomics
Sample tests for comparing radiomics calculations between CERR and Pyradiomics are detailed in [Comparison with Pyradiomics](https://github.com/cerr/CERR/wiki/Comparison-with-Pyradiomics).