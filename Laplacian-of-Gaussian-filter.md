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

## Sample filter configuration

The following settings can be used to (1) apply the standard LoG filter with σ=1.5mm and cutoff=6mm, after cropping around the specified structure and padding by 6 voxel widths and (2) calculate first-order statistics from the filtered image.

```json
{

"structures": ["ROI"],

"imageType": {
  		  "LoG_IBSI": {
                                 "Sigma_mm": [1.5,1.5],
                                 "CutOff_mm": [6,6]
			      }
	    },

"settings": {		   
                
                   "padding": {
                                "cropToMaskBounds": "yes",
                                "method": "mirror",  
                                "size": [6,6,0]
			       },
    
                   "firstOrder": { 
				            "offsetForEnergy": 0,
                                            "binNumEntropy": 64
                                 }

    }
}

```

  
## Sample code
```` matlab

global planC
indexS = planC{end};

strC = {planC{indexS.structures}.structureName};
structsC = paramS.structures;
structNum = getMatchingIndex(structsC{1},strC,'EXACT');


%% 1. Apply filter using JSON configuration
paramFile = 'CERR/Unit_Testing/settings_for_comparisons)/IBSIPhase2-1ID2a.json';
paramS = getRadiomicsParamTemplate(paramFile);
planC = generateTextureMapFromPlanC(planC,[],structNum,paramFile);


%% 2. Apply filter and extract radiomic features using JSON configuration
paramFile = 'CERR/Unit_Testing/settings_for_comparisons)/IBSIPhase2-2ID3a.json';
scanNum = getStructureAssociatedScan(structNum,planC);
paramS = getRadiomicsParamTemplate(paramFile);
cerrFeatS = calcGlobalRadiomicsFeatures(scanNum, structNum, paramS, planC);  


%% 3. Apply filter by manually passing parameters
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

%a. IBSI-compliant LoG filter
sigmaV = [3,3,3]; %sigma (mm)
cutOffV = [12,12,12]; %sigma (mm)

logIBSI3M = logFiltIBSI(scan3M ,sigmaV,cutOffV,pixelSizeV)


%b. ITK-compliant LoG filter 
sigma = 3;

%LoG filter (ITK)
logITK3M = recursiveLOG(scan3M,sigma,PixelSizeV);
````

## References
1. [Improving Deriche-style recursive Gaussian filters](https://www.mathworks.com/help/images/ref/fspecial.html#f2-294801)
2. [ITK](https://itk.org/Doxygen/html/classitk_1_1LaplacianRecursiveGaussianImageFilter.html)
3. [IBSI](https://www.overleaf.com/project/5da9e0b82f399f0001ad3970)