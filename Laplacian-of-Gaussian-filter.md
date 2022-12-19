The Laplacian computes the second spatial derivative of an image, useful for highlighting edges. To reduce the noise-sensitivity in approximating a second derivative measurement, smoothing is first performed using a Gaussian filter. These two operations are combined in the Laplacian of Gaussian (LoG) filter.

## Standard LoG (IBSI-compliant)
g<sub>σ</sub>[k] = − 1/σ<sup>2</sup> (1/√2πσ)<sup>D</sup> (D − ||k||<sup>2</sup>/σ<sup>2</sup>) e<sup>−||k||<sup>2</sup>/2σ2</sup>   

σ     - Standard deviation of the Gaussian controls the scale of the operator   
D     - Dimensionality (2-2D, 3-3D)  
k     - [k1, k2, k3] image directions  
||k|| - Filter radius  

* **Usage**
```` matlab
log3M = logFiltIBSI(img3M,sigmaV,cutOffV,PixelSizeV)
````
where img3M is the 3D image, sigmaV is a 3x1 vector of the Gaussian smoothing widths(mm), cutoffV is a 3x1 vector of filter cutoffs (mm) (Note: Filter size = 2.*cutOffV+1), and PixelSizeV is a 3x1 vector specifying physical sizes of voxels (mm) along y, x and z dimensions.   

## Recursive LoG (ITK compliant)
CERR provides a recursive implementation of the LoG filter for improved speed and compatibility with the ITK implementation.

* **Usage**
```` matlab
log3M = recursiveLOG(img3M,sigma,PixelSizeV)
````
  
## Example
```` matlab
%Get scan array
global planC
indexS = planC{end};
scanNum = 1;
scan3M = single(planC{indexS.scan}(scanNum).scanArray) - ...
        planC{indexS.scan}(scanNum).scanInfo(1).CTOffset;

%Get voxel size (mm)
dy = planC{indexS.scan}(scanNum).scanInfo(1).grid1Units;
dx = planC{indexS.scan}(scanNum).scanInfo(1).grid2Units;
dz = planC{indexS.scan}(scanNum).scanInfo(2).zValue - ...
     planC{indexS.scan}(scanNum).scanInfo(1).zValue;
dx = abs(dx);
dy = abs(dy);
dz = abs(dz);
pixelSizeV = [dy, dx, dz]*10; % convert from cm to mm

%1. IBSI-compliant LoG filter
sigmaV = [3,3,3]; %sigma (mm)
cutOffV = [12,12,12]; %sigma (mm)

logIBSI3M = logFiltIBSI(scan3M ,sigmaV,cutOffV,pixelSizeV)


%2. ITK-compliant LoG filter 
sigma = 3;

%LoG filter (ITK)
logITK3M = recursiveLOG(scan3M,sigma,PixelSizeV);
````

## References
1. [Improving Deriche-style recursive Gaussian filters](https://www.mathworks.com/help/images/ref/fspecial.html#f2-294801)
2. [ITK](https://itk.org/Doxygen/html/classitk_1_1LaplacianRecursiveGaussianImageFilter.html)
3. [IBSI](https://www.overleaf.com/project/5da9e0b82f399f0001ad3970)