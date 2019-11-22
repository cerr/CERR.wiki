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
