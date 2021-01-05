# Components

### 1. Segmentations and dose distributions 
CERR archives contain RT/Image objects stored in a MATLAB cell array variable named 'planC'. The ROE plug-in extracts relevant information (dose distribution, segmentations of normal structures and tumors, etc) from CERR archives. 

  Dose bins and volume histograms are computed within ROE using the following functions distributed with CERR:
  ```matlab 
    [dosesV,volsV] = getDVH(structNum,planNum,planC);
    [doseBinsV,volHistV] = doseHist(dosesV,volsV,binWidth);
  ```  
  *Note:* binWidth = .05 by default.
  
## 2.Treatment protocols, dosimetric models, and clinical criteria
Treatment protocols, dosimetric model parameters, and clinical criteria are defined via [JSON](http://www.json.org/). For further information see [JSON settings for ROE](https://github.com/cerr/CERR/wiki/JSON-settings-for-ROE) or [sample](https://github.com/cerr/CERR/tree/master/CERR_core/PlanAnalysis/sampleFilesForROE) files distributed with CERR. 


## 3. Predictive models
Predicted outcomes (TCP/BED and NTCP) are calculated using user-defined Matlab functions. Several such functions for [select models](https://github.com/cerr/CERR/wiki/Dosimetric-models) are distributed with CERR.  

The following syntax should be used to define custom functions:  
  ```matlab  
     outcome = functionName(paramS, doseBinsV, volBinsV)
  ```

   For models based on multiple structures, dose and volume bins are passed as cell arrays.
   ```matlab  
     outcome = functionName(paramS, doseBinsC, volBinsC)
   ```

  where  `paramS` is a dictionary of model parameters generated from the model .json file. To access parameter values, use
  ```matlab  
   paramVal = paramS.parameterName.val;
  ```
 