# Intensity volume histogram (IVH) features

The following IVH features are supported:
* mean:
* max:
* min:
* I50:
* range:
* Ix:
* MOHx:
* MOCx:
* IabsX:
* Vx:
* VabsX:

## Example function call
```` matlab
xForIxV: percentage volume
xAbsForIxV: absolute volume [cc]
xForVxV: percent intensity cutoff
xAbsForVxV: absolute intensity cutoff [HU]

featureS.ivhFeaturesS = getIvhParams(structNum, scanNum, IVHBinWidth,...
    xForIxV, xAbsForIxV, xForVxV, xAbsForVxV,planC);
````