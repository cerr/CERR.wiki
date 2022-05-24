## Requirements

* Python
* Compatible Simple ITK package

## Usage

* Specify path to Python installation prior to launching Matlab 
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:path/to/python

* Specify path to SimpleITK via [CERROptions.json](https://github.com/cerr/CERR/blob/master/CERR_core/CERROptions.json)
"sitkLibPath": "path/to/python/Lib/site-packages/"

* Define JSON [configurations](https://github.com/cerr/CERR/wiki/Texture-calculation) for texture calculation

```matlab
global planC
strNum = 1;
configFilePath = '/path/to/config.json';
planC = generateTextureMapFromPlanC(planC,strNum,configFilePath );
```

## Usage 