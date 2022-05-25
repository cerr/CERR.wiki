CERR provides a [wrapper](https://github.com/cerr/CERR/blob/31fea0881d4e4c8652d127f34da789d443fcea07/CERR_core/PlanMetrics/heterogenity_metrics/sitkWrapper.m) to extend access to image filters in the SimpleITK package.

## Requirements
* CERR
* Python
* Compatible SimpleITK package

## Usage

* Specify path to Python installation prior to launching Matlab  
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:path/to/python
```

* Specify path to SimpleITK via [CERROptions.json](https://github.com/cerr/CERR/blob/master/CERR_core/CERROptions.json)
```
"sitkLibPath": "path/to/python/Lib/site-packages/"
```

* Define JSON [configurations](https://github.com/cerr/CERR/wiki/Texture-calculation) for texture calculation. Supported filters include: GradientImageFilter, HistogramMatchingImageFilter, LaplacianRecursiveGaussianImageFilter, N4BiasFieldCorrectionImageFilter, and N4BiasAndHistogramCorrectionImageFilter. 

```matlab
global planC
strNum = 1;
configFilePath = '/path/to/config.json';
planC = generateTextureMapFromPlanC(planC,strNum,configFilePath );
```
