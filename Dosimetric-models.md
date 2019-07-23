## Using dosimetric models in CERR

* ### Location

  [CERR_core/ModelImplementationLibrary/DosimetricModels](https://github.com/cerr/CERR/tree/master/CERR_core/ModelImplementationLibrary/DosimetricModels)
  

* ### Configuration files
  Parameters for various prediction models are set up via configuration files located at   [CERR_core/ModelImplementationLibrary/DosimetricModels/Models](https://github.com/cerr/CERR/tree/master/CERR_core/ModelImplementationLibrary/DosimetricModels/Models)


* ### Function signature

  Dosimetric models in CERR have the following signature:  

  ```matlab  
     prediction = modelName(paramS, doseBinsV, volBinsV)
  ```
  + 'paramS' is a dictionary of model parameters of the form:

  ```matlab  
     paramS.parameterName.val = paramVal;
  ```
  
     Input parameters may be defined either by altering the JSON model files or via code using the above syntax.

  +  Volumetric dose and structures defined in planC are used to compute dose and volume bins as follows:

  ```matlab 
    [dosesV,volsV] = getDVH(structNum,planNum,planC);
    [doseBinsV,volHistV] = doseHist(dosesV,volsV,binWidth);  %Note: Default DVHBinWidth is specified in CERROptions.json 
  ```
 
   For models requiring DVH metrics from multiple structures, dose and volume bins should be passed as cell arrays.
   ```matlab  
     prediction = functionName(paramS, doseBinsC, volBinsC)
   ```

* ### Classes of available models 

<p align="center">
  <img src ="https://github.com/aditiiyer/wiki-images/blob/master/dosimetricModelsTable.png">
</p>


* ### Examples

``` matlab

global planC;
binWidth = 0.05;
CERRpath = getCERRPath;

%Example 1 : Wijsman Esophagitis model

modelPath = fullfile(CERRpath,'ModelImplementationLibrary\DosimetricModels\Models\Esophagitis (Wijsman).json');
modelS = loadjson(modelPath);
paramS = modelS.parameters;
structNum = 1; %Structure no. corresponding to esophagus
planNum = 1;   

[dosesV,volsV] = getDVH(structNum,planNum,planC);
[doseBinsV,volHistV] = doseHist(dosesV,volsV,binWidth); 
ntcp =  feval(modelS.function,paramS,doseBinsV,volHistV);


%Example 2 : Appelt Pneumonitis model

modelPath = fullfile(CERRpath,'ModelImplementationLibrary\DosimetricModels\Models\Pneumonitis (Appelt).json');
modelS = loadjson(modelPath);
paramS = modelS.parameters;
structNum = 2; %Structure no. corresponding to Lung-GTV
planNum = 1;   

%-- E.g. altering model parameters via code---
% For a former smoker aged > 63 years:
paramS.formerSmoker.val = 1;
paramS.over63yrs.val = 1;

[dosesV,volsV] = getDVH(structNum,planNum,planC);
[doseBinsV,volHistV] = doseHist(dosesV,volsV,binWidth); 
ntcp =  feval(modelS.function,paramS,doseBinsV,volHistV);

%Example 3 : Sean-Walsh TCP model (prostate cancer)

global planC;

modelPath = fullfile(CERRpath,'ModelImplementationLibrary\DosimetricModels\Models\Prostate TCP (Sean Walsh).json');
modelS = loadjson(modelPath);
paramS = modelS.parameters;

structNum = 3; 
planNum = 1;   
paramS.numFractions.val = 5; %Define no. of fractions


[dosesV,volsV] = getDVH(structNum,planNum,planC);
[doseBinsV,volHistV] = doseHist(dosesV,volsV,binWidth); 
tcp =  feval(modelS.function,paramS,doseBinsV,volHistV);
```