### Purpose
Radiotherapy Outcomes Explorer (ROE) is a plug-in to CERR for exploring the clinical impact of scaling dose on Tumor Control Probability (TCP) and Normal Tissue Complication Probability (NTCP) in radiotherapy.

### Architecture
* Volumetric dose and structures are read from CERR archives.
* Protocols and model parameters are defined via [JSON](http://www.json.org/).  
  Sample .json files are available in: _CERR\CERR_core\PlanAnalysis\sampleFilesForROE_
* Predicted outcomes (TCP/NTCP) are calculated using user-defined Matlab functions. User-defined functions follow the signature:  
  ```matlab  
     outcome = functionName(paramS, doseBinsV, volV)
  ```
  where `paramS` is a dictionary of model parameters generated from the model .json file. To access parameter values, use
  ```matlab  
   paramVal = paramS.parameterName.val;
  ```
  For reference, see _logitFn.m_.
  

### Using ROE

* [[Load|Viewer#load_plan]] the CERR archive containing pre-defined structures and dose plan.
<p align = "center">
<img src = "https://user-images.githubusercontent.com/14824313/28782629-b4a1aa88-75db-11e7-8c1b-90132ff819d0.png">
</p>  

> Treatment plan, showing GTV, lung excluding GTV, and esophagus, with prescription dose scaled to 100  


* Specify the path to protocol and model .json files in CERROptions.m
```matlab   
edit CERROptions.m

%-- Paths to protocol, model, and criteria files for ROE
optS.ROEProtocolPath = 'your path here'; 
optS.ROEModelPath = 'your path here';

```

To use the sample files (_CERR\CERR_core\PlanAnalysis\sampleFilesForROE_) , set paths as:
```matlab   
samplePath = fullfile(getCERRPath,'planAnalysis','sampleFilesForROE');
optS.ROEProtocolPath = [samplePath,filesep,'Protocols']; 
optS.ROEModelPath = [samplePath,filesep,'Models'];
```

* Launch ROE by typing `ROE` into Matlab's Command window.

* Click `Select protocol` to choose from the list of available protocols. Click on the name of a protocol to view associated models. Click on individual models to select the associated structures and dose plan. Edit model parameters as required. 
<p align = "center">
<img src = "https://user-images.githubusercontent.com/14824313/28783000-eb713726-75dc-11e7-8e9e-7c022bc4c307.png">
</p>

<p align = "center">
<img src = "https://user-images.githubusercontent.com/14824313/28783702-2c293f5a-75df-11e7-9b25-3faa34aa0507.png">
</p>

*  Click `Plot` to evaluate the available models and generate a plot of outcomes versus dose scale factor.
<p align = "center">
<img src = "https://user-images.githubusercontent.com/14824313/28783744-49d3a216-75df-11e7-94db-a694fd58f04c.png">
</p>


