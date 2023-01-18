CERR provides tests to compare CERR's radiomics calculation with [ITK](https://itk.org/) and [Pyradiomics](https://github.com/Radiomics/pyradiomics) ITK and pyradiomics. ITK and pyradiomics should be installed separately in order to run these tests. 

Test functions use a randomly generated matrix as the input image and a bounded mask. The same matrix and mask are passed to pyradiomics/ITK. Each feature value is compared between with CERR and a percentage value of difference is calculated and displayed. 

The pyradiomics parameter file pyradParams.yaml contains basic settings that will return the features listed below. Customizing these settings is possible by modifying this file following the [pyradiomics documentation](http://pyradiomics.readthedocs.io/en/latest/customization.html?highlight=yaml). The wrapper for pyradiomics is [pyFeatureExtraction.py] which calculates radiomics features using pyradiomics. 

The test suite covers the following:

### Scalar radiomics features between CERR and ITK
| Feature Class | Test  |
|---------|-------|
| [GLCM](https://github.com/cerr/CERR/wiki/GLCM_global_features)   | [testGlobalGLCM.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/testGlobalGLCM.m) |
| [GLRLM](https://github.com/cerr/CERR/wiki/GLRLM_global_features)   | [testRunLength.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/testRunLength.m)|

### Patch-wise radiomics features between CERR and ITK
| Feature Class | Test  |
|---------|-------|
| [GLCM](https://github.com/cerr/CERR/wiki/Haralick-texture-features) | [testPatchwiseGLCM.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/testPatchwiseGLCM.m) | 

### Scalar radiomics features between CERR and Pyradiomics
| Features Class | Test  |
|---------|-------|
|[First-order statistics](https://github.com/cerr/CERR/wiki/First-order-statistics), [GLCM](https://github.com/cerr/CERR/wiki/Haralick-texture-features) , [GLRLM](https://github.com/cerr/CERR/wiki/GLRLM_global_features), [NGLDM](https://github.com/cerr/CERR/wiki/NGLDM_global_features), [GLSZM](https://github.com/cerr/CERR/wiki/GLSZM_global_features)|[compareRadiomicsWithPyradOriginalImgNoInterp.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/compareRadiomicsWithPyradOriginalImgNoInterp.m)|


### Pre-processing filters between CERR and Pyradiomics
| Filter type | Test  |
|---------|-------|
|[Wavelet](https://github.com/cerr/CERR/wiki/Wavelet-filter), [LoG](https://github.com/cerr/CERR/wiki/Laplacian-of-Gaussian-filter) |[comparePyradFilters.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/comparePyradFilters.m)|

### Radiomics calculations on filtered images between CERR & Pyradiomics
| Filter type | Test  |
|---------|-------|
|[Wavelet](https://github.com/cerr/CERR/wiki/Wavelet-filter) | [compareRadiomicsWithPyradWaveletImgNoInterp.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/compareRadiomicsWithPyradWaveletImgNoInterp.m)  |
