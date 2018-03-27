Inter-software tests are written to match CERR's radiomics calculation with ITK and pyradiomics. ITK and pyradiomics should be installed in order to run these tests. The test wrappers for ITK and pyradiomics are provided. 

Test functions use a randomly generated matrix as the input image and a bounded mask. The same matrix and mask are passed to pyradiomics/ITK. Each feature value is compared between with CERR and a percentage value of difference is calculated and displayed. 

The pyradiomics parameter file pyradParams.yamml contains basic settings that will return the features listed below. Customizing these settings is possible by modifying this file following the [pyradiomics documentation](http://pyradiomics.readthedocs.io/en/latest/customization.html?highlight=yaml). The wrapper for pyradiomics is [pyFeatureExtraction.py] which calculates radiomics features using pyradiomics. 

The test suite covers the following:

## Pre-processing filters 
#### [Wavelet](https://github.com/cerr/CERR/wiki/Wavelet-filter) filtered image features between CERR and pyradiomics

#### [Laplacian Of Gaussian](https://github.com/cerr/CERR/wiki/Laplacian-of-Gaussian-filter) filtered image features between CERR and pyradiomics

## Scalar radiomics features
#### [First order statistics](https://github.com/cerr/CERR/wiki/First-order-statistics) between CERR and pyradiomics
test1stOrderStatsWithPyrad.m 


#### [Shape features](https://github.com/cerr/CERR/wiki/Shape-features) between CERR and pyradiomics
testShapeParamsWithPyrad.m 


#### [GLCM features](https://github.com/cerr/CERR/wiki/GLCM_global_features) between CERR and pyradiomics
testGLCMWithPyrad.m 


#### [GLRLM features](https://github.com/cerr/CERR/wiki/GLRLM_global_features) between CERR and ITK
[testRunLength.m](https://github.com/cerr/CERR/blob/master/Unit_Testing/tests_for_cerr/testRunLength.m) 


#### [GLRLM features](https://github.com/cerr/CERR/wiki/GLRLM_global_features) between CERR and pyradiomics
testRLMWithPyrad.m 


#### [GLSZM features](https://github.com/cerr/CERR/wiki/GLSZM_global_features) between CERR and pyradiomics
testSizeZoneWithPyrad.m 


#### [NGTDM features](https://github.com/cerr/CERR/wiki/NGTDM_global_features) between CERR and pyradiomics
testNGTDMWithPyrad.m 


#### [NGLDM features](https://github.com/cerr/CERR/wiki/NGLDM_global_features) between CERR and pyradiomics
testNGLDMWithPyrad.m 


## Patch-wise radiomics features
#### [Haralick features](https://github.com/cerr/CERR/wiki/Haralick-texture-features) between CERR and ITK

