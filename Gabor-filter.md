Gabor filters are bandpass filters, used in image processing for feature extraction and texture analysis. They consist of a Gaussian filter modified by a complex sinusoid.

<a href="https://www.codecogs.com/eqnedit.php?latex=g(x,y;\lambda,\theta,\psi,\sigma,\gamma)&space;=&space;\exp\left(-\frac{x'^2&plus;\gamma^2y'^2}{2\sigma^2}\right)\exp\left(i\left(2\pi\frac{x'}{\lambda}&plus;\psi\right)\right)&space;\\" target="_blank"><img src="https://latex.codecogs.com/gif.latex?g(x,y;\lambda,\theta,\psi,\sigma,\gamma)&space;=&space;\exp\left(-\frac{x'^2&plus;\gamma^2y'^2}{2\sigma^2}\right)\exp\left(i\left(2\pi\frac{x'}{\lambda}&plus;\psi\right)\right)&space;\\" title="g(x,y;\lambda,\theta,\psi,\sigma,\gamma) = \exp\left(-\frac{x'^2+\gamma^2y'^2}{2\sigma^2}\right)\exp\left(i\left(2\pi\frac{x'}{\lambda}+\psi\right)\right) \\" /></a>  


<a href="https://www.codecogs.com/eqnedit.php?latex=where&space;\&space;x'&space;=&space;x&space;\cos\theta&space;&plus;&space;y&space;\sin\theta\&space;\&space;and&space;\&space;\&space;y'&space;=&space;-x&space;\sin\theta&space;&plus;&space;y&space;\cos\theta\," target="_blank"><img src="https://latex.codecogs.com/gif.latex?where&space;\&space;x'&space;=&space;x&space;\cos\theta&space;&plus;&space;y&space;\sin\theta\&space;\&space;and&space;\&space;\&space;y'&space;=&space;-x&space;\sin\theta&space;&plus;&space;y&space;\cos\theta\," title="where \ x' = x \cos\theta + y \sin\theta\ \ and \ \ y' = -x \sin\theta + y \cos\theta\," /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=x&space;=&space;-r,...0,..r&space;,&space;\&space;y&space;=&space;-r,...0,..r" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x&space;=&space;-r,...0,..r&space;,&space;\&space;y&space;=&space;-r,...0,..r" title="x = -r,...0,..r , \ y = -r,...0,..r" /></a>  

r - Kernel size (Produces a mask of size 2r+1 x 2r+1)

<a href="https://www.codecogs.com/eqnedit.php?latex=\omega" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\omega" title="\omega" /></a> - Wavelength of the sinusoidal factor  

<a href="https://www.codecogs.com/eqnedit.php?latex=\theta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\theta" title="\theta" /></a> - Orientation of the normal to the parallel stripes of a Gabor function  

<a href="https://www.codecogs.com/eqnedit.php?latex=\psi" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\psi" title="\psi" /></a> - Phase offset 

<a href="https://www.codecogs.com/eqnedit.php?latex=\sigma" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma" title="\sigma" /></a> - Standard deviation of the Gaussian envelope  

<a href="https://www.codecogs.com/eqnedit.php?latex=\lambda" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\lambda" title="\lambda" /></a> - Spatial aspect ratio, specifying the ellipticity of the support of the Gabor function

### Even symmetric filter:  
<a href="https://www.codecogs.com/eqnedit.php?latex=g(x,y;\lambda,\theta,\psi,\sigma,\gamma)&space;=&space;\exp\left(-\frac{x'^2&plus;\gamma^2y'^2}{2\sigma^2}\right)\cos\left(2\pi\frac{x'}{\lambda}&plus;\psi\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?g(x,y;\lambda,\theta,\psi,\sigma,\gamma)&space;=&space;\exp\left(-\frac{x'^2&plus;\gamma^2y'^2}{2\sigma^2}\right)\cos\left(2\pi\frac{x'}{\lambda}&plus;\psi\right)" title="g(x,y;\lambda,\theta,\psi,\sigma,\gamma) = \exp\left(-\frac{x'^2+\gamma^2y'^2}{2\sigma^2}\right)\cos\left(2\pi\frac{x'}{\lambda}+\psi\right)" /></a>


### Odd symmetric filter  
<a href="https://www.codecogs.com/eqnedit.php?latex=g(x,y;\lambda,\theta,\psi,\sigma,\gamma)&space;=&space;\exp\left(-\frac{x'^2&plus;\gamma^2y'^2}{2\sigma^2}\right)\sin\left(2\pi\frac{x'}{\lambda}&plus;\psi\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?g(x,y;\lambda,\theta,\psi,\sigma,\gamma)&space;=&space;\exp\left(-\frac{x'^2&plus;\gamma^2y'^2}{2\sigma^2}\right)\sin\left(2\pi\frac{x'}{\lambda}&plus;\psi\right)" title="g(x,y;\lambda,\theta,\psi,\sigma,\gamma) = \exp\left(-\frac{x'^2+\gamma^2y'^2}{2\sigma^2}\right)\sin\left(2\pi\frac{x'}{\lambda}+\psi\right)" /></a>
