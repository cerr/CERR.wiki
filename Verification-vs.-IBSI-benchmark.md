### Comparing CERR's radiomics implementation against IBSI benchmarks 

A test script is provided to compare CERR's radiomics calculation against the benchmarks provided by the [IBSI](https://ibsi.readthedocs.io/en/latest/index.html). 

* **Dataset** : The reference Lung CT phantom made available by the IBSI are [distributed](https://github.com/cerr/CERR/tree/master/Unit_Testing/data_for_cerr_tests/IBSI1_CT_phantom) with CERR. 

* **Settings**: JSON-format [files](https://github.com/cerr/CERR/tree/master/Unit_Testing/settings_for_comparisons) with settings for feature extraction following [IBSI configuration C](https://ibsi.readthedocs.io/en/latest/05_Reference_data_sets.html#configuration-c) areprovided. 

### Running the comparison

The following returns feature values computed using CERR, corresponding IBSI benchmark values, and the percentage difference from the benchmark computed on the reference dataset for configuration 'C'.

```
[cerrFeatS,IBSIfeatS,pctDiffS] = compareRadiomicsWithIBSIOrigImgWithInterp;
```
