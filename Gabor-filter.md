A bandpass filter consisting of a Gaussian filter modified by a complex sinusoid. Gabor filters are useful for extracting multi-directional and multi-scale texture information.

g<sub>σ,λ,γ,θ</sub>[k] = e−<sup>(X<sub>θ</sub><sup>2</sup>+γY<sub>θ</sub><sup>2</sup>)/2σ<sup>2</sup> +j2πX<sub>θ</sub>/λ</sup> &nbsp;&nbsp;&nbsp; [1] 

where  
σ - Standard deviation of the Gaussian envelope   
λ - Wavelength of the sinusoidal factor  
γ - Spatial aspect ratio, specifying the ellipticity of the support of the Gabor function  
θ - Orientation of elliptic Gaussian axes at the orientation. We define θ to turn clockwise in the axial plane.
X,Y - Image directions (X goes from left to right with increasing grid index values, Y goes from top to bottom with increasing grid index values)

and X<sub>θ</sub>, Y<sub>θ</sub> define the elliptic Gaussian axes at orientation θ via the 2D rotation matrix [cosθ sinθ; sinθ −cosθ].

## References

1. [IBSI reference manual](https://www.overleaf.com/project/5da9e0b82f399f0001ad3970)
