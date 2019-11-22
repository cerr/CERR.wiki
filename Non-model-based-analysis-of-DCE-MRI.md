CERR provides tools to compute the time to half-peak (TTHP) and signal at half-peak (SHP) from DCE-MR sequences.

## Requirements
The planC archive must include only the required DCE-MR scans (to be analyzed). Scans all time points should be merged into a single CERR file.

## Example 
```matlab
  
%Example-1 (using default settings)
  
global planC;
strNum = 1;          %Structure of interest
%Compute TTHP, SHP     
[t50Map3M,s50Map3M,planC] = TTHP_main(planC,strNum);
  
%Example-2 (define optional inputs)
  
tempSmoothFlag = 1;       %Flag for turning on (1) or off (0) temporal smoothing of the time–signal kinetic curve
                          % Note: Default = 0 if not specified.
resampFlag = 1;           %Flag for turning on (1) or off (0) interpolation of the signal at a uniform sample rate of 1/0.01s
                          % Note: Default = 0 if not specified.
fSize = 5;
fSigma = 2;
filtV =  [fSize,fSigma];  %Parameters (filter size & sigma) for spatial smoothing of images prior to analysis
                          %Note: Default: no smoothing if filtV is not specified.
  
%Compute TTHP, SHP        
[t50Map3M,s50Map3M,planC] = TTHP_main(planC,strNum,tempSmoothFlag,resampFlag,filtV);
```

## Usage
1. Run TTHP_main as in the examples above.
2. A window pops up, showing the average signal intensity within the selected ROI as a function of time points in the acquisition. Enter the no. of time points to skip until the start of the uptake curve when prompted.

<p align = "center">
<img src = "https://github.com/cerr/wiki-images/blob/master/uptakeCurve.png">
</p>

3. Maps of TTHP and SHP are stored in planC as pseudo-scans for display using the CERR Viewer.