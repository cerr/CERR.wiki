Inter-software tests are written to match CERR's radiomics calculation with ITK and pyradiomics. ITK and pyradiomics should be installed in order to run these tests. The test wrappers for ITK and pyradiomics are provided. 

Test functions use a randomly generated matrix as the input image and a bounded mask. The same matrix and mask are passed to pyradiomics/ITK. Each feature value is compared between with CERR and a percentage value of difference is calculated and displayed. 

The pyradiomics parameter file pyradParams.yamml contains basic settings that will return the features listed below. Customizing these settings is possible by modifying this file following the [pyradiomics documentation](http://pyradiomics.readthedocs.io/en/latest/customization.html?highlight=yaml). The wrapper for pyradiomics is [pyFeatureExtraction.py] which calculates radiomics features using pyradiomics. 

The test suite covers the following:

### Scalar radiomics features between CERR and ITK
| Feature Class | Test  |
|---------|-------|
| [GLCM](https://github.com/cerr/CERR/wiki/GLCM_global_features)   | [testGlobalGLCM.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/testGlobalGLCM.m) |
| [GLRLM](https://github.com/cerr/CERR/wiki/GLRLM_global_features)   | [testRunLength.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/testRunLength.m)|


### Scalar radiomics features between CERR and pyradiomics
| Feature Class | Test  |
|---------|-------|
| [First order statistics](https://github.com/cerr/CERR/wiki/First-order-statistics)   | [test1stOrderStatsWithPyrad.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/test1stOrderStatsWithPyrad.m) |
| [Shape](https://github.com/cerr/CERR/wiki/Shape-features)   | [testShapeParamsWithPyrad.m](https://github.com/cerr/CERR/commit/f5701e0ce4d21194b9e93c2a25dfc83e188dc48d)|
| [GLCM](https://github.com/cerr/CERR/wiki/GLCM_global_features)   | [testGLCMWithPyrad.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/testGLCMWithPyrad.m) |
| [GLRLM](https://github.com/cerr/CERR/wiki/GLRLM_global_features)   | [testRLMWithPyrad.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/testRLMWithPyrad.m)|
| [GLSZM](https://github.com/cerr/CERR/wiki/GLSZM_global_features)   | [testSizeZoneWithPyrad.m](https://github.com/cerr/CERR/commit/fed61c974181b53104f75f734e7b315ff9f06fdb)|
| [NGTDM](https://github.com/cerr/CERR/wiki/NGTDM_global_features)   | [testNGTDMWithPyrad.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/testNGTDMWithPyrad.m)|
| [NGLDM](https://github.com/cerr/CERR/wiki/NGLDM_global_features)   | [testNGLDMWithPyrad.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/testNGLDMWithPyrad.m)|

### Patch-wise radiomics features between CERR and ITK
| Feature Class | Test  |
|---------|-------|
| [GLCM](https://github.com/cerr/CERR/wiki/Haralick-texture-features) | [testPatchwiseGLCM.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/testPatchwiseGLCM.m) | 

### Pre-processing filters between CERR and pyradiomics
| Feature Class | Test  |
|---------|-------|
|[Wavelet](https://github.com/cerr/CERR/wiki/Wavelet-filter) |   |
|[Laplacian Of Gaussian](https://github.com/cerr/CERR/wiki/Laplacian-of-Gaussian-filter) |   |


