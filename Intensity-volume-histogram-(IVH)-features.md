# Intensity volume histogram (IVH) features

The following IVH features are supported:
1. mean: The mean of the histogram
2. max: The maximum of the histogram
3. min: The minimum of the histogram
4. I50: The median intensity.
5. range: maximum - minimum.
6. Ix: The minimum intensity to the hottest x% volume.
7. MOHx: The mean of the hottest x% volume. 
8. MOCx: The mean of the coldest x% volume.
9. IabsX: the minimum intensity to the hottest x cc volume.
10. Vx: Volume getting at least x% of the maximum intensity.
11. VabsX: Volume getting at least x units of intensity.

## Example function call
```` matlab
xForIxV: percentage volume
xAbsForIxV: absolute volume [cc]
xForVxV: percent intensity cutoff
xAbsForVxV: absolute intensity cutoff [HU]

ivhFeaturesS = getIvhParams(structNum, scanNum, IVHBinWidth,...
    xForIxV, xAbsForIxV, xForVxV, xAbsForVxV,planC);
````