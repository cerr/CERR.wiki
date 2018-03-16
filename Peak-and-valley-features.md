# Peak and Valley features
The peak feature is based on the [IBSI](https://arxiv.org/pdf/1612.07003.pdf) definition in section 4.2.2.  the mean intensity is calculated within a neighbourhood for every voxel in the ROI intensity mask. The highest and the lowest intensity peak values represent the peak and valley respectively. The user can specify the radius in the three orthogonal axes. The radius can be defined in voxel as well as physical units.

## Example function call:
```` matlab
featureS.peakValleyFeatureS = getImPeakValley(maskBoundingBox3M,...
    volToEval, radiusV, 'vox');
````