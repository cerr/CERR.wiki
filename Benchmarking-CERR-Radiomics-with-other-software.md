# Comparing CERR's radiomic computations against IBSI benchmarks 

## IBSI 1
The [IBSI 1](https://theibsi.github.io/ibsi1/) initiative established a standardized workflow and reference values to calibrate various software implementations of commonly-used radiomic features. We provide a test script to compare features computed using CERR against IBSI benchmarks.

* **Dataset** : The [reference](https://github.com/theibsi/data_sets/tree/master/ibsi_1_digital_phantom) Lung CT phantom provided by the IBSI was imported to `planC` format, [distributed](https://github.com/cerr/CERR/tree/master/Unit_Testing/data_for_cerr_tests/IBSI1_CT_phantom) with CERR. 

* **Settings**: JSON-format files [IBSIconfigC_avg](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/IBSIconfigC_avg.json) and [IBSIconfigC_merge](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/IBSIconfigC_merge.json) for feature extraction using CERR and matching  [IBSI configuration C](https://ibsi.readthedocs.io/en/latest/05_Reference_data_sets.html#configuration-c) are provided. 

* **Run IBSI-1 calculations using CERR**
```matlab
config = 'C'; %Either 'A' or 'C'
cerrFeatS = calcIBSI1PhantomRadiomics(config);
```

* **Compare calculations to benchmark**: The following call returns features computed on the reference phantom for configuration 'C' using CERR, the corresponding benchmark values from the IBSI, and the percentage differences between the two. 

```matlab
[cerrFeatS,IBSIfeatS,pctDiffS] = compareRadiomicsWithIBSI1OrigImgWithInterp;
```

#### IBSI-1 computations using Pyradiomics (via CERR)

* **Settings**: YAML format files [pyRadConfigC_avg.yaml](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/pyRadConfigC_avg.yaml) and [pyRadConfigC_merge.yaml](https://github.com/cerr/CERR/blob/master/Unit_Testing/settings_for_comparisons/pyRadConfigC_merge.yaml) matching IBSI configuration C are provided. 

The following returns percentage differences in feature values computed using Pyradiomics from the IBSI benchmark values computed on the reference dataset for configuration 'C'.

``` matlab
diffPyRadS = comparePyradWithIBSIOrigImgWithInterp;
```

## IBSI 2
The [IBSI 2](https://theibsi.github.io/ibsi2/) initiative aims to standardize the implementation of commonly-used convolutional image filters.

### Phase-1
* **Dataset** : Synthetic phantoms [distributed](https://github.com/theibsi/data_sets/tree/master/ibsi_2_digital_phantom) by the IBSI were imported to [`planC` archives](https://github.com/cerr/CERR/tree/master/Unit_Testing/data_for_cerr_tests/IBSI2_synthetic_phantoms)

* **Settings**: JSON-format [files](https://github.com/cerr/CERR/tree/master/Unit_Testing/settings_for_comparisons) (IBSI2-1ID*.json) are provided to apply convolutional filters matching [phase 1](https://arxiv.org/pdf/2006.05470.pdf) specifications.

* **Unit testing**: `testConvolutionalFilters.m` compares filter responses as currently implemented in CERR with those submitted to IBSI2 phase-1 to ensure continued compliance.

### Phase-2
* **Dataset** : The CT phantom [distributed](https://github.com/theibsi/data_sets/tree/master/ibsi_2_ct_radiomics_phantom) by the IBSI was imported to [`planC` format](https://github.com/cerr/CERR/tree/master/Unit_Testing/data_for_cerr_tests/IBSI2_CT_phantom/). 

* **Settings**: JSON-format [files](https://github.com/cerr/CERR/tree/master/Unit_Testing/settings_for_comparisons)(IBSI2-2ID*.json) are provided with settings for feature extraction matching [phase 2](https://arxiv.org/pdf/2006.05470.pdf) specifications.

* **Unit testing**: `testIBSI2Features.m` compares feature extraction as currently implemented in CERR with those [submitted](https://github.com/cerr/CERR/tree/testing/Unit_Testing/data_for_cerr_tests/IBSI2_CT_phantom/IBSIphase2-2_CERR_features.csv) to IBSI2 phase-2 to ensure continued compliance.

### Phase-3
* **Settings**: JSON-format [files](https://github.com/cerr/CERR/tree/master/Unit_Testing/settings_for_comparisons)(IBSI2-3ID*.json) with settings for  feature extraction following [phase 3](https://arxiv.org/pdf/2006.05470.pdf) specifications are provided. 

## Comparing CERR radiomics with PyRadiomics
See [documentation](https://github.com/cerr/CERR/wiki/Comparison-with-Pyradiomics) for sample tests comparing radiomics calculations between CERR and Pyradiomics.


## Citation
 * Iyer, A., E. LoCastro, H. Veeraraghavan, J. Deasy, and A. Apte (2022). IBSI-Compatible Convolutional Image Texture Filters in CERR, Med. Phys. 49 (6), pp. E686. 