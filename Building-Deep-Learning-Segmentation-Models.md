CERR facilitates data pre-processing and export to HDF5 format for training Deep Learning-based auto-segmentation models, beginning with DICOM or CERR-format files. 

## Index

* [Pipeline](https://github.com/cerr/CERR/wiki/Building-Deep-Learning-Segmentation-Models#pipeline)
* [Usage](https://github.com/cerr/CERR/wiki/Building-Deep-Learning-Segmentation-Models#usage)
* [Setting up configuration files](https://github.com/cerr/CERR/wiki/JSON-configuration-for-deep-learning-based-segmentation)
* [Pre-processing methods](https://github.com/cerr/CERR/wiki/Image-preprocessing-for-deep-learning-based-segmentation)


***

## Citing CERR's framework for building and deploying deep learning segmentation models 
Iyer, A., LoCastro, E., Apte, A. P., Veeraraghavan, H., & Deasy, J. O. Portable framework to deploy deep learning segmentation models for medical images. bioRxiv. https://www.biorxiv.org/content/10.1101/2021.03.17.435903v1. Published March 19, 2021.


### Pipeline
<img src ="https://github.com/cerr/wiki-images/blob/master/DL_preprocessing_pipeline.png" width="1000">


***


### Usage

``` matlab
paramFilename = 'path/to/configuration/file';
inputDir = 'path/to/input/files';                    %Directory with DICOM or CERR-format files.
outputDir = 'path/to/output/directory';
prepareSegDataset(paramFilename,inputDir,outputDir);
```