CERR provides tests to compare CERR's radiomics calculation with [ITK](https://itk.org/). ITK should be installed on the host computer in order to run these tests. 

Test functions use a randomly generated matrix as the input image and a bounded mask. The same matrix and mask are passed to ITK. Each feature value is compared between with CERR and a percentage value of difference is calculated and displayed. 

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

