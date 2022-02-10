Gabor filters are bandpass filters, used in image processing for feature extraction and texture analysis. They consist of a Gaussian filter modified by a complex sinusoid:

g<sub>σ,λ,γ,θ</sub>[k] = e−<sup>(X<sub>θ</sub>+γY<sub>θ</sub>)/2σ<sup>2</sup> +j2πK<sub>1</sub>λ</sup> &nbsp;&nbsp;&nbsp; [1] 

where  
σ - Standard deviation of the Gaussian envelope   
λ - Wavelength of the sinusoidal factor  
γ - Spatial aspect ratio, specifying the ellipticity of the support of the Gabor function  
θ - Orientation of the normal to the parallel stripes of a Gabor function  
X,Y - Image directions (X goes from left to right with increasing grid index values, Y goes from top to bottom with increasing grid index values)

and X<sub>θ</sub>, Y<sub>θ</sub> define the elliptic Gaussian axes at orientation θ via the 2D rotation matrix [cosθ sinθ; sinθ −cosθ].

## References

1. [IBSI reference manual](https://www.overleaf.com/project/5da9e0b82f399f0001ad3970)
