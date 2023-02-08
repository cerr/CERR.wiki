The Laplacian computes the second spatial derivative of an image, useful for highlighting edges. To reduce the noise-sensitivity in approximating a second derivative measurement, smoothing is first performed using a Gaussian filter. These two operations are combined in the Laplacian of Gaussian (LoG) filter.

## Standard LoG (IBSI-compliant)
g<sub>σ</sub>[k] = − 1/σ<sup>2</sup> (1/√2πσ)<sup>D</sup> (D − ||k||<sup>2</sup>/σ<sup>2</sup>) e<sup>−||k||<sup>2</sup>/2σ2</sup>   

σ     - Standard deviation of the Gaussian controls the scale of the operator   
D     - Dimensionality (2-2D, 3-3D)  
k     - [k1, k2, k3] image directions  
||k|| - Filter radius  

### Filter parameters  
* Sigma_mm: Gaussian smoothing width in physical units (mm)  
* Cutoff_mm: Filter radius in physical units (mm)  
* VoxelSize_mm : Voxel dimensions [dx, dy, dz] of input image (mm) (*Note: Not required if using JSON settings file)

## Recursive LoG (ITK compliant)  
CERR provides a recursive implementation of the LoG filter for improved speed and compatibility with the ITK implementation.    
  
### Filter parameters  
* Sigma_mm : Gaussian smoothing width in physical units (mm)    

## Usage  
Filters can be applied by manually creating a dictionary of parameters or passing them via JSON-format configuration files.  

* **Dictionaries** are created using the syntax: 
```matlab
paramS.<parameter_name>.val = <value>;
```  

where `parameter_name` is one of the supported filter parameters listed above and `value`, one of the associated arguments.


* **Sample filter configuration**  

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

Configurations are parsed and converted to parameter dictionaries using

```matlab
paramFile = 'Path/to/config_file.json'
paramS = getRadiomicsParamTemplate(paramFile);

```

### Generating filtered images
``` matlab
global planC
strNum = 1;
scanNum = [];  % leave empty when passing structNum to automatically identify associated scan index
planC = generateTextureMapFromPlanC(planC,scanNum,strNum,paramS)
```

### Extracting radiomic features
``` matlab
global planC
scanNum  = 1;
strNum = 2; 
featureS = calcGlobalRadiomicsFeatures(scanNum, structNum, paramS, planC);
```
## References
1. [Improving Deriche-style recursive Gaussian filters](https://www.mathworks.com/help/images/ref/fspecial.html#f2-294801)
2. [ITK](https://itk.org/Doxygen/html/classitk_1_1LaplacianRecursiveGaussianImageFilter.html)
3. [IBSI](https://www.overleaf.com/project/5da9e0b82f399f0001ad3970)