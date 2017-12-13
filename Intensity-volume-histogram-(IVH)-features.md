# Intensity volume histogram (IVH) features

The following IVH features are supported

## Example function call
```` matlab
xForIxV: percentage volume
xAbsForIxV: absolute volume [cc]
xForVxV: percent intensity cutoff
xAbsForVxV: absolute intensity cutoff [HU]

featureS.ivhFeaturesS = getIvhParams(structNum, scanNum, IVHBinWidth,...
    xForIxV, xAbsForIxV, xForVxV, xAbsForVxV,planC);
````