# Shape (Morphological) features

These features are computed according to the definitions in [IBSI](https://arxiv.org/pdf/1612.07003.pdf) section 4.1. Shape features  describe  geometric  aspects  of  a  region  of  interest  (ROI),  such  as
area and volume. Marching Cubes algorithm is used to build the outer surface mesh.


## The following shape features are supported
1. <a href="https://www.codecogs.com/eqnedit.php?latex=Surface&space;Area&space;=&space;\displaystyle\sum^{N_{triangles}}_{i=1}{\frac{1}{2}|\text{a}_i\text{b}_i&space;\times&space;\text{a}_i\text{c}_i|}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Surface&space;Area&space;=&space;\displaystyle\sum^{N_{triangles}}_{i=1}{\frac{1}{2}|\text{a}_i\text{b}_i&space;\times&space;\text{a}_i\text{c}_i|}" title="Surface Area = \displaystyle\sum^{N_{triangles}}_{i=1}{\frac{1}{2}|\text{a}_i\text{b}_i \times \text{a}_i\text{c}_i|}" align="middle"/></a>

2. <a href="https://www.codecogs.com/eqnedit.php?latex=Volume&space;=&space;\displaystyle\sum^{N_{voxels}}_{i=1}{v_i}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Volume&space;=&space;\displaystyle\sum^{N_{voxels}}_{i=1}{v_i}" title="Volume = \displaystyle\sum^{N_{voxels}}_{i=1}{v_i}" align="middle"/></a>

3. <a href="https://www.codecogs.com/eqnedit.php?latex=Filled&space;Volume&space;=&space;\displaystyle\sum^{N_{voxels}}_{i=1}{v_i}&space;&plus;&space;\displaystyle\sum^{N_{holes}}_{i=1}{v_i}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Filled&space;Volume&space;=&space;\displaystyle\sum^{N_{voxels}}_{i=1}{v_i}&space;&plus;&space;\displaystyle\sum^{N_{holes}}_{i=1}{v_i}" title="Filled Volume = \displaystyle\sum^{N_{voxels}}_{i=1}{v_i} + \displaystyle\sum^{N_{holes}}_{i=1}{v_i}" align="middle"/></a>

4. <a href="https://www.codecogs.com/eqnedit.php?latex=\textit{compactness&space;1}&space;=&space;\frac{Volume}{\sqrt{\pi&space;SurfaceArea^3}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textit{compactness&space;1}&space;=&space;\frac{Volume}{\sqrt{\pi&space;SurfaceArea^3}}" title="\textit{compactness 1} = \frac{Volume}{\sqrt{\pi SurfaceArea^3}}" align="middle"/></a>

5. <a href="https://www.codecogs.com/eqnedit.php?latex=\textit{compactness&space;2}&space;=&space;36&space;\pi&space;\frac{Volume^2}{SurfaceArea^3}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textit{compactness&space;2}&space;=&space;36&space;\pi&space;\frac{Volume^2}{SurfaceArea^3}" title="\textit{compactness 2} = 36 \pi \frac{Volume^2}{SurfaceArea^3}" align="middle"/></a>

6. <a href="https://www.codecogs.com/eqnedit.php?latex=\textit{surface&space;to&space;volume&space;ratio}&space;=&space;\frac{Surface&space;Area}{V}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textit{surface&space;to&space;volume&space;ratio}&space;=&space;\frac{Surface&space;Area}{V}" title="\textit{surface to volume ratio} = \frac{Surface Area}{V}" align="middle"/></a>

7. <a href="https://www.codecogs.com/eqnedit.php?latex=\textit{sphericity}&space;=&space;\frac{\sqrt[3]{36&space;\pi&space;V^2}}{SurfaceArea}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textit{sphericity}&space;=&space;\frac{\sqrt[3]{36&space;\pi&space;V^2}}{SurfaceArea}" title="\textit{sphericity} = \frac{\sqrt[3]{36 \pi V^2}}{SurfaceArea}" align="middle"/></a>

8. max3dDiameter: The largest pairwise Euclidean distance between surface voxels in the ROI

9. max2dDiameterAxialPlane: The largest pairwise Euclidean distance between axial-plane surface voxels in the ROI.

10. max2dDiameterSagittalPlane: The largest pairwise Euclidean distance between sagittal-plane surface voxels in the ROI.

11. max2dDiameterCoronalPlane: The largest pairwise Euclidean distance between coronal-plane surface voxels in the ROI.

12. <a href="https://www.codecogs.com/eqnedit.php?latex=\textit{major&space;axis}&space;=&space;4&space;\sqrt{\lambda_{\text{major}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textit{major&space;axis}&space;=&space;4&space;\sqrt{\lambda_{\text{major}}}" title="\textit{major axis} = 4 \sqrt{\lambda_{\text{major}}}" align="middle"/></a>

13. <a href="https://www.codecogs.com/eqnedit.php?latex=\textit{minor&space;axis}&space;=&space;4&space;\sqrt{\lambda_{\text{minor}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textit{minor&space;axis}&space;=&space;4&space;\sqrt{\lambda_{\text{minor}}}" title="\textit{minor axis} = 4 \sqrt{\lambda_{\text{minor}}}" align="middle"/></a>

14. <a href="https://www.codecogs.com/eqnedit.php?latex=\textit{least&space;axis}&space;=&space;4&space;\sqrt{\lambda_{\text{least}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textit{least&space;axis}&space;=&space;4&space;\sqrt{\lambda_{\text{least}}}" title="\textit{least axis} = 4 \sqrt{\lambda_{\text{least}}}" align="middle"/></a>

15. <a href="https://www.codecogs.com/eqnedit.php?latex=\textit{elongation}&space;=&space;\sqrt{\frac{\lambda_{\text{minor}}}{\lambda_{\text{major}}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textit{elongation}&space;=&space;\sqrt{\frac{\lambda_{\text{minor}}}{\lambda_{\text{major}}}}" title="\textit{elongation} = \sqrt{\frac{\lambda_{\text{minor}}}{\lambda_{\text{major}}}}" align="middle"/></a>

16. <a href="https://www.codecogs.com/eqnedit.php?latex=\textit{flatness}&space;=&space;\sqrt{\frac{\lambda_{\text{least}}}{\lambda_{\text{major}}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textit{flatness}&space;=&space;\sqrt{\frac{\lambda_{\text{least}}}{\lambda_{\text{major}}}}" title="\textit{flatness} = \sqrt{\frac{\lambda_{\text{least}}}{\lambda_{\text{major}}}}" align="middle"/></a>


## Example function call
``` matlab
global planC

% Define the structure index
structNum = 1;

% Call the shape calculator
shapeS = getShapeParams(structNum,planC)

```

Mesh calculation might run out of memory in case of very fine resolution. Downsampling helps in such situations. Just provide the additional input which specifies the number of rows/columns/slices to downsample the region of interest. For example,

````
rcsV = [30,30,20];
shapeS = getShapeParams(structNum,planC,rcsV);
````

Shape calculation also accepts binary matrix containing the structure segmentation. The following example demonstrates such a calculation. 

```` matlab
% mask3M is the binary mask containing the structure segmentation. It can be passed from an external application or obtained from CERR as follows:
mask3M = getUniformStr(structNum,planC);

% Get the associated scan index
scanNum = getStructureAssociatedScan(structNum, planC)

% Get the x,y,z grid spacing
[xValsV, yValsV, zValsV] = getUniformScanXYZVals(planC{indexS.scan}(scanNum));
yValsV = fliplr(yValsV);
xValsV = xValsV(minc:maxc);
yValsV = yValsV(minr:maxr);
zValsV = zValsV(mins:maxs);

% Crop the mask
[minr, maxr, minc, maxc, mins, maxs] = compute_boundingbox(mask3M);
maskBoundingBox3M = mask3M(minr:maxr,minc:maxc,mins:maxs);

% call the shape calculator
shapeS = getShapeParams(mask3M, {xValsV, yValsV, zValsV});
````
