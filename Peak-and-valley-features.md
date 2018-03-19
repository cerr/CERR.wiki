# Peak and Valley features
The peak feature is based on the [IBSI](https://arxiv.org/pdf/1612.07003.pdf) definition in section 4.2.2.  the mean intensity is calculated within a neighbourhood for every voxel in the ROI intensity mask. The highest and the lowest intensity peak values represent the peak and valley respectively. The user can specify the radius in the three orthogonal axes. The radius can be defined in voxel as well as physical units.

## Example function call:
```` matlab
% Define the scan index
scanNum = 1;

% Define the structure index
structNum = 1;

% Define the neighborhood radius in x,y,z directions
radiusV = [1 1 1];

% Define the units for neighborhood radius 
units = 'vox';

% Call the feature calculator
peakValleyFeatureS = getImPeakValley(structNum,...
    scanNum, radiusV, units);
````
Note that scan and structure matrices can be passed directly as follows:
```` matlab
peakValleyFeatureS = getImPeakValley(maskM,...
    scanM, radiusV, units );
````