## Using dosimetric models in CERR

* ### Location

  CERR_core/ModelImplementationLibrary/DosimetricModels
  
  
* ### Function signature

  Dosimetric models in CERR have the following signature:  

  ```matlab  
     prediction = modelName(paramS, doseBinsV, volBinsV)
  ```
  + 'paramS' is a dictionary of model parameters of the form:

  ```matlab  
     paramS.parameterName.val = paramVal;
  ```
  
  +  Volumetric dose and structures defined in planC are used to compute dose and volume bins as follows:

  ```matlab 
    [dosesV,volsV] = getDVH(structNum,planNum,planC);
    [doseBinsV,volHistV] = doseHist(dosesV,volsV,binWidth);  %Note: Default DVHBinWidth is specified in CERROptions.json 
  ```
 
   For models requiring DVH metrics from multiple structures, dose and volume bins should be passed as cell arrays.
   ```matlab  
     prediction = functionName(paramS, doseBinsC, volBinsC)
   ```

## Classes of available models 

<p align="center">
  <img src ="https://github.com/aditiiyer/wiki-images/blob/b84feaf672c699e3e761fd26bf26195bda4ef871/dosimetricModelsTable.png">
</p>
