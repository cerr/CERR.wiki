A bandpass filter consisting of a Gaussian filter modified by a complex sinusoid. Gabor filters are useful for extracting multi-directional and multi-scale texture information.

g<sub>σ,λ,γ,θ</sub>[k] = e−<sup>(X<sub>θ</sub><sup>2</sup>+γY<sub>θ</sub><sup>2</sup>)/2σ<sup>2</sup> +j2πX<sub>θ</sub>/λ</sup> &nbsp;&nbsp;&nbsp; [1] 

where  
σ - Standard deviation of the Gaussian envelope   
λ - Wavelength of the sinusoidal factor  
γ - Spatial aspect ratio, specifying the ellipticity of the support of the Gabor function  
θ - Orientation of elliptic Gaussian axes at the orientation. We define θ to turn clockwise in the axial plane.
X,Y - Image directions (X goes from left to right with increasing grid index values, Y goes from top to bottom with increasing grid index values)

and X<sub>θ</sub>, Y<sub>θ</sub> define the elliptic Gaussian axes at orientation θ via the 2D rotation matrix [cosθ sinθ; sinθ −cosθ].


## Sample filter configuration
The following settings can be used to (1) apply Gabor filters at a number of orientations and return their average. This examples shows a filter with σ= 5mm, λ=2mm, γ=1.5, θ=π/8, π/4,...,2π radians, applied after cropping around the specified structure and padding by 10 voxel widths,  and (2) calculate first-order statistics from the filtered image.

```json
{

"structures": ["ROI"],

"imageType": {
  		  "Gabor": {
			    	"Sigma_mm": 5,
				"Wavlength_mm": 2,
                                "SpatialAspectRatio": 1.5,
                                "Orientation":[22.5,45,67.5,90,112.5,135,157.5,180,202.5,225,247.5,270,292.5,315,337.5,360],
                                "OrientationAggregation": "average",
                                "ImagePlane": "Axial"
			   }
	    },

"settings": {		   

                   "padding": {
                                "cropToMaskBounds": "yes",
                                "method": "mirror",  
                                "size": [10,10,0]
                              },

                   "firstOrder": { 
				     "offsetForEnergy": 0,
                                     "binNumhEntropy":64
                                 }
                              
	    }

}

```

## 3D implementation
To approximate 3D filtering, a 2D Gabor filters is applied to each orthogonal plane, followed by averaging response maps across the planes.

```json
"imageType": {
  		  "Gabor": {
			    	"Sigma_mm": 5,
				"Wavlength_mm": 2,
                                "SpatialAspectRatio": 1.5,
                                "Orientation":[22.5,45,67.5,90,112.5,135,157.5,180,202.5,225,247.5,270,292.5,315,337.5,360],
                                "ImagePlane": ["Axial","Sagittal","Coronal"],
                                "PlaneAggregation": "average"
			   }
	    }

```

## References

1. [IBSI reference manual](https://www.overleaf.com/project/5da9e0b82f399f0001ad3970)
