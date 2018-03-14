# Shape (Morphological) features

These features are computed according to the definitions in [IBSI](https://arxiv.org/pdf/1612.07003.pdf) section 4.1. Shape features  describe  geometric  aspects  of  a  region  of  interest  (ROI),  such  as
area and volume. Delaunay triangulation (as opposed to the IBSI suggested Marching Cubes) is used to build the outer surface mesh due to its availability with base MATLAB.

## The following shape features are supported
* surfArea:
* Volume: <a href="https://www.codecogs.com/eqnedit.php?latex=Volume&space;=&space;\displaystyle\sum^{N_{voxels}}_{i=1}{v_i}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Volume&space;=&space;\displaystyle\sum^{N_{voxels}}_{i=1}{v_i}" title="Volume = \displaystyle\sum^{N_{voxels}}_{i=1}{v_i}" /></a>
* filled Volume:
* Compactness1:
* Compactness2:
* spherical Disproportion:
* sphericity:
* surface to Volume ratio:

## Example function call
``` matlab
featureS.shapeS = getShapeParams(maskBoundingBox3M, ...
{xValsV, yValsV, zValsV}, paramS.shapeParamS.rcsV);
```
