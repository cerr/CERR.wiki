# Peak and Valley features
The peak feature is based on the [IBSI](https://arxiv.org/pdf/1612.07003.pdf) definition in section 4.4.2. The user can specify the radius in the three orthogonal axes. The radius can be defined in voxel as well as physical units.

## Example function call:
```` matlab
featureS.peakValleyFeatureS = getImPeakValley(maskBoundingBox3M,...
    volToEval, radiusV, 'vox');
````