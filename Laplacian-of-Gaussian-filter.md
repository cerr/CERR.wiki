The Laplacian is a measure of the second spatial derivative of an image, that captures rapid intensity change. To reduce the noise-sensitivity in approximating a second derivative measurement, smoothing is first performed using a Gaussian filter. These two operations are combined in the Laplacian of Gaussian (LoG) filter.

## Gaussian filter  

A Gaussian filter of size _NxN_ is approximated by the kernel:

<a href="https://www.codecogs.com/eqnedit.php?latex=h_g(x,y)&space;=&space;e^{-\frac{(x^2&plus;y^2)}{2\sigma^2}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?h_g(x,y)&space;=&space;e^{-\frac{(x^2&plus;y^2)}{2\sigma^2}}" title="h_g(x,y) = e^{-\frac{(x^2+y^2)}{2\sigma^2}}" /></a>  

<a href="https://www.codecogs.com/eqnedit.php?latex=x&space;=&space;-\frac{N-1}{2},...\frac{N-1}{2}&space;\&space;,&space;\&space;\&space;y&space;=&space;-\frac{N-1}{2},...\frac{N-1}{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x&space;=&space;-\frac{N-1}{2},...\frac{N-1}{2}&space;\&space;,&space;\&space;\&space;y&space;=&space;-\frac{N-1}{2},...\frac{N-1}{2}" title="x = -\frac{N-1}{2},...\frac{N-1}{2} \ , \ \ y = -\frac{N-1}{2},...\frac{N-1}{2}" /></a>

## Laplacian of Gaussian filter

The _NxN_ LoG kernel is given by

<a href="https://www.codecogs.com/eqnedit.php?latex=h(x,y)&space;=&space;\frac{(x^2&space;&plus;&space;y^2&space;-&space;2\sigma^2)&space;h_g(x,y)}{\sigma^4\sum_x\sum_y&space;h_g(x,y)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?h(x,y)&space;=&space;\frac{(x^2&space;&plus;&space;y^2&space;-&space;2\sigma^2)&space;h_g(x,y)}{\sigma^4\sum_x\sum_y&space;h_g(x,y)}" title="h(x,y) = \frac{(x^2 + y^2 - 2\sigma^2) h_g(x,y)}{\sigma^4\sum_x\sum_y h_g(x,y)}" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=x&space;=&space;-\frac{N-1}{2},...\frac{N-1}{2}&space;\&space;,&space;\&space;\&space;y&space;=&space;-\frac{N-1}{2},...\frac{N-1}{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x&space;=&space;-\frac{N-1}{2},...\frac{N-1}{2}&space;\&space;,&space;\&space;\&space;y&space;=&space;-\frac{N-1}{2},...\frac{N-1}{2}" title="x = -\frac{N-1}{2},...\frac{N-1}{2} \ , \ \ y = -\frac{N-1}{2},...\frac{N-1}{2}" /></a>


## References
1. [Mathworks documentation] (https://www.mathworks.com/help/images/ref/fspecial.html#f2-294801)