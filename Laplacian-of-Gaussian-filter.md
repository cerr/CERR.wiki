The Laplacian is a measure of the second spatial derivative of an image, that captures rapid changes in intensity. To reduce the noise-sensitivity in approximating a second derivative measurement, smoothing is first performed using a Gaussian filter. These two operations are combined in the Laplacian of Gaussian (LoG) filter.

## Recursive LoG
CERR provides a recursive implementation of the LoG filter for improved speed.

## Usage
```` matlab
log3M = recursiveLOG(img3M,sigma,PixelSizeV)
````

* *img3M*: 3D image  
* *sigma*: Gaussian smoothing width in physical units (mm).  
* *PixelSizeV* : 3-element vector containing physical sizes of voxels along y, x and z dimensions.   
             Note: Must be in mm to match DICOM/ITK.  
  
## Example
```` matlab
%Get scan array
global planC
indexS = planC{end};
scanNum = 1;
scan3M = single(planC{indexS.scan}(scanNum).scanArray) - ...
        planC{indexS.scan}(scanNum).scanInfo(1).CTOffset;

%Define sigma (mm)
sigma = 3;

%Get voxel size (mm)
dy = planC{indexS.scan}(scanNum).scanInfo(1).grid1Units;
dx = planC{indexS.scan}(scanNum).scanInfo(1).grid2Units;
dz = planC{indexS.scan}(scanNum).scanInfo(2).zValue - ...
     planC{indexS.scan}(scanNum).scanInfo(1).zValue;
dx = abs(dx);
dy = abs(dy);
dz = abs(dz);
PixelSizeV = [dy, dx, dz]*10; % convert from cm to mm

%LoG filter
log3M = recursiveLOG(scan3M,sigma,PixelSizeV);
````

## References
1. [Improving Deriche-style recursive Gaussian filters](https://www.mathworks.com/help/images/ref/fspecial.html#f2-294801)
2. [ITK](https://itk.org/Doxygen/html/classitk_1_1LaplacianRecursiveGaussianImageFilter.html)