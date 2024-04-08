## Setup

### 1. Load CERR archive

[[Open up|Viewer#load_plan]] the CERR archive containing pre-defined structures and dose plan in the Viewer 
<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/ROEplan.png">
</p>
  
<p align="center"> Treatment plan, showing GTV, lung excluding GTV, and esophagus, with prescription dose scaled to 100 </p>

### 2. Specify paths to input JSON files

The path to [sample](https://github.com/cerr/CERR/tree/master/CERR_core/PlanAnalysis/sampleFilesForROE) protocols, models and criteria is used by default. This path may be modified to point to a different directory containing user-specified protocol/model/criteria files.

In [CERROptions.json](https://github.com/cerr/CERR/blob/master/CERR_core/CERROptions.json):
```matlab   

"ROEProtocolPath" : "your/path/to/protocolsDir", 
"ROEModelPath" : "your/path/to/modelsDir",
"ROECriteriaPath" : "your/path/to/criteriaDir"
```

## Using the interface

**1.** Launch ROE by typing `ROE` into Matlab's Command window. 
 
**2.** Click `Select baseline fractionation` to choose from the list of available fractionation schemes. All schemesavailable in "ROEProtocolPath" are listed.
 
<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/ROEProtocolSel.png">
</p>

**3.** Click on 'Baseline fractionations' [1] to display the list of available protocols. Select a fractionation scheme [2] to display the list of associated models and available dose plans.


<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/ROEUsage.png">
</p>


**4.** Select from available dose plans [5].

**5.**  Specify prescribed dose (Gy) for selected plan. [4]
ROE scales the input dose array based on total dose for the selected fractionation and actual (prescribed) dose.

<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/ROEUsage.png">
</p>

**6.** Click on each of the listed models [3] and select required structures [6]. 

**7.** Modify patient-specific model input parameters as needed [7].

**8.** Choose a display mode [8] and click `Plot` [9] to visualize the predicted outcomes.
         
  * **Display modes**  
  ROE supports 4 different display modes:  
     * Plot NTCP vs. BED (only supported where JSON configuration for BED model is available in `ROEModelPath`)  
     * Plot NTCP vs. TCP (only supported where JSON configuration for TCP model is available in `ROEModelPath`)  
     * Scale fraction size : Plot outcomes as a function of fraction size. The x-axis represents fractional scale applied to original input fraction size (scale=1 corresponds to original protocol).  
     * Scale fraction number: Plot outcomes as a function of fraction number. The x-axis represents difference in no. of fractions from the input protocol (change in fraction num=0 corresponds to original protocol).  

  * **Examples**  

<p align = "center">
  <img src="https://github.com/aditiiyer/wiki-images/blob/master/ROEPlotByFrxsize.png" height="300" width="300">
  <img src="https://github.com/aditiiyer/wiki-images/blob/master/ROEPlotByNfrx.png" height="300" width="300">
</p>

**9.** Verify structure selections from CERR archive vs. required NTCP/TCP/BED model inputs.

<p align = "center">
<img src = "https://github.com/aditiiyer/wiki-images/blob/master/validateStruct.png">
</p>

* ### Displaying clinical limits
ROE incorporates user-defined limits on NTCP and dose-volume constraints. The first operative clinical limit for each protocol is displayed by default, with an additional interface to view/hide selected constraints or to cycle through available constraints in their order of violation. These options are available under the `Constraints` tab of the GUI.  
  
Expandable tool-tips provide information on the violated constraints, scaled fraction size or fraction number resulting in the violation, and the corresponding NTCP and tumor BED.   
  
<p align = "center">
<img src="https://github.com/aditiiyer/wiki-images/blob/master/constraints.png">
</p>
  
## Demos
[NSCLC patient](https://mskcc.box.com/s/wrply29k9hfs6ufm5wkp2ltkyeqmqlfk)
