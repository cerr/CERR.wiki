### Purpose
Radiotherapy Outcomes Explorer (ROE) is a plug-in to CERR for exploring the clinical impact of scaling dose on Tumor Control Probability (TCP) and Normal Tissue Complication Probability (NTCP) in radiotherapy.

### Architecture
* Volumetric dose and structures are read from CERR archives.
* Protocols and model parameters are defined via [JSON](http://www.json.org/).  
  Sample .json files are available in: _CERR\CERR_core\PlanAnalysis\sampleFilesForROE_
* Predicted outcomes (TCP/NTCP) are calculated using user-defined Matlab functions. User-defined functions follow the signature:  
  ```matlab  
     outcome = functionName(paramS, doseBinsV, volBinsV)
  ```
  where 
  +  `paramS` is a dictionary of model parameters generated from the model .json file. To access parameter values, use
  ```matlab  
   paramVal = paramS.parameterName.val;
  ```
  *For further reference, see `logitFn.m`*.

  +  Dose and volume bins
  ```matlab 
    [dosesV,volsV] = getDVH(structNum,planNum,planC);
    [doseBinsV,volHistV] = doseHist(dosesV,volsV,binWidth);
  ```
  *Note: binWidth = .05 by default.*  
     
   For models with multiple structures, dose and volume bins are passed as cell arrays.
   ```matlab  
     outcome = functionName(paramS, doseBinsC, volBinsC)
   ```

### Using ROE

## Load the dose plan

* [[Load|Viewer#load_plan]] the CERR archive containing pre-defined structures and dose plan.
<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/ROEplan.png">
</p>
  
> Treatment plan, showing GTV, lung excluding GTV, and esophagus, with prescription dose scaled to 100  

 + Note : The prescribed dose and number of fractions must be stored in planC.  
 
``` matlab
planNum = 1;
indexS = planC{end};
planC{indexS.dose}(planNum).prescribedDose = 60;
planC{indexS.dose}(planNum).numFractions = 30;
```

## Define the location of the .json files

* Specify the path to .json files defining the protocols, models, and criteria in CERROptions.m
```matlab   
edit CERROptions.m

%-- Paths to protocol, model, and criteria files for ROE
optS.ROEProtocolPath = 'path\to\protocolsFolder'; 
optS.ROEModelPath = 'path\to\modelsFolder';
optS.ROECriteriaPath = 'path\to\criteriaFolder';
```

*Note : To use the sample files distributed with CERR (_CERR\CERR_core\PlanAnalysis\sampleFilesForROE_), these paths should be set to:*  

```matlab   
samplePath = fullfile(getCERRPath,'planAnalysis','sampleFilesForROE');
optS.ROEProtocolPath = [samplePath,filesep,'Protocols']; 
optS.ROEModelPath = [samplePath,filesep,'Models'];
optS.ROECriteriaPath = [samplePath,filesep,'Criteria'];
```

## Using ROE

* Launch ROE by typing `ROE` into Matlab's Command window.

* Click `Select protocol` to choose from the list of available protocols. Click on individual protocols to view the list of associated models. 
<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/ROEProtocolSel.png">
</p>

* Click on any of the listed models to display and modify the associated parameters, structures and dose plan.

<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/ROEUsage.png">
</p>

*  Click `Plot` to evaluate the available models and generate a plot of outcomes versus dose scale factor.
<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/ROEPlot.png">
</p>

