CERR provides a [wrapper](https://github.com/cerr/CERR/blob/31fea0881d4e4c8652d127f34da789d443fcea07/CERR_core/PlanMetrics/heterogenity_metrics/sitkWrapper.m) to extend access to seelct image filters in the SimpleITK package. See `sitkWrapper.m` for supported filters.


## Requirements
* CERR
* Python [compatible with Matlab version](https://www.mathworks.com/content/dam/mathworks/mathworks-dot-com/support/sysreq/files/python-compatibility.pdf)
* [NumPy](https://numpy.org/install/)
* [SimpleITK](https://simpleitk.readthedocs.io/en/master/gettingStarted.html#python-binary-files) 

## Usage

* Specify path to Python installation prior to launching Matlab  
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:path/to/python
```

* Specify path to SimpleITK via [CERROptions.json](https://github.com/cerr/CERR/blob/master/CERR_core/CERROptions.json)
```
"sitkLibPath": "path/to/python/Lib/site-packages/"
```

## Filter parameters  

* paramS.sitkFilterName.val : SITK filter name. Supported filters include: GradientImageFilter, HistogramMatchingImageFilter, LaplacianRecursiveGaussianImageFilter, N4BiasFieldCorrectionImageFilter, and N4BiasAndHistogramCorrectionImageFilter.  
* paramS.(parName).val : Required parameters ('parName') for SITK filter  


```matlab
global planC
strNum = 1;
configFilePath = '/path/to/config.json';
planC = generateTextureMapFromPlanC(planC,strNum,configFilePath );
```
