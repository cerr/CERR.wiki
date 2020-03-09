## Purpose
Radiotherapy Outcomes Explorer (ROE) is a plug-in to CERR for exploring the clinical impact of scaling dose on Tumor Control Probability (TCP) and Normal Tissue Complication Probability (NTCP) in radiotherapy.

## ROE Architecture

* Protocols, model parameters, and clinical limits are defined via [JSON](http://www.json.org/).  
  Sample .json files are available in: _CERR\CERR_core\PlanAnalysis\sampleFilesForROE_  

* Predicted outcomes (TCP/BED and NTCP) are calculated using user-defined Matlab functions. These custom functions must follow the signature:  
  ```matlab  
     outcome = functionName(paramS, doseBinsV, volBinsV)
  ```
  where  `paramS` is a dictionary of model parameters generated from the model .json file. To access parameter values, use
  ```matlab  
   paramVal = paramS.parameterName.val;
  ```
  E.g. See [`logitFn.m`](CERR_core/ModelImplementationLibrary/DosimetricModels/logitFn.m).  

* Dose distributions and ROI masks are extracted from CERR archives.
  Dose and volume bins are computed using the following CERR functions:
  ```matlab 
    [dosesV,volsV] = getDVH(structNum,planNum,planC);
    [doseBinsV,volHistV] = doseHist(dosesV,volsV,binWidth);
  ```
  *Note: binWidth = .05 by default.*  
     
   For models based on multiple structures, dose and volume bins are passed as cell arrays.
   ```matlab  
     outcome = functionName(paramS, doseBinsC, volBinsC)
   ```

## Using ROE

### 1. Load CERR archive

* [[Load|Viewer#load_plan]] the CERR archive containing pre-defined structures and dose plan.
<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/ROEplan.png">
</p>
  
<p align="center"> Treatment plan, showing GTV, lung excluding GTV, and esophagus, with prescription dose scaled to 100 </p>

* The prescribed dose (Gy) must be stored in planC.   
> Example
``` matlab
global planC
indexS = planC{end};
planNum = 1;
planC{indexS.dose}(planNum).prescribedDose = 60;
```

### 2. Specify locations of JSON files

* By default, the sample protocols, models and criteria in CERR_core/PlanAnalysis/sampleFilesForROE/ are available for use. This path may be modified to point to a different directory containing user-specified protocol/model/criteria files.

In CERROptions.json:
```matlab   

"ROEProtocolPath" : "your\path\to\protocolsDir", 
"ROEModelPath" : "your\path\to\modelsDir",
"ROECriteriaPath" : "your\path\to\criteriaDir"
```

## Using the interface

1.Launch ROE by typing `ROE` into Matlab's Command window.  
2. Click `Select protocol` to choose from the list of available protocols.  
 
<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/ROEProtocolSel.png">
</p>

3. Click on 'Protocols' [1] to display the list of available protocols. Selecting a protocol [2] produces an expanded tree listing associated models and available dose plans.


<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/ROEUsage.png">
</p>


4. Select from available dose plans [4].

5. Click on any of the listed models [3] and provide structure names required for each model [5]. Modify model input parameters as needed [6].

6. Choose a display mode [7] and click `Plot` [8] to evaluate the available models 


* ### Plotting outcomes as a function of fraction size or fraction number  

Select between "Vary fraction size" and "Vary no. fractions" to view plots of outcomes vs. fraction size and number, respectively.
</p>
<div>
  <img src="https://github.com/aditiiyer/wiki-images/blob/master/ROEPlotByFrxsize.png" height="300" width="300">
  <img src="https://github.com/aditiiyer/wiki-images/blob/master/ROEPlotByNfrx.png" height="300" width="300">
</div>

* ### Displaying clinical limits
ROE incorporates user-defined limits on NTCP and dose-volume constraints. The first operative clinical limit for each protocol is displayed by default, with an additional interface to view/hide selected constraints or to cycle through available constraints in their order of violation. Expandable tool-tips provide information on the violated constraints, scaled fraction size or fraction number resulting in the violation, and the corresponding NTCP and tumor BED. 

<p align = "center">
<img src="https://github.com/aditiiyer/wiki-images/blob/master/constraints.png">
</p>