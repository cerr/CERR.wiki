Sobel filters are used to compute the magnitude and direction of the local gradient in 2-D.  

## Kernels

The horizontal gradient (G<sub>x</sub>) is approximated by the convolution of image 'I' with kernel F<sub>x</sub>:  

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=F_x&space;=&space;\begin{bmatrix}&space;-1&space;&&space;0&space;&&space;1\\&space;-2&&space;0&&space;2\\&space;-1&space;&&space;0&&space;1&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?F_x&space;=&space;\begin{bmatrix}&space;-1&space;&&space;0&space;&&space;1\\&space;-2&&space;0&&space;2\\&space;-1&space;&&space;0&&space;1&space;\end{bmatrix}" title="F_x = \begin{bmatrix} -1 & 0 & 1\\ -2& 0& 2\\ -1 & 0& 1 \end{bmatrix}" /></a>
</div>  

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=G_x&space;=&space;I&space;*&space;F_x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?G_x&space;=&space;I&space;*&space;F_x" title="G_x = I * F_x" /></a>
</div>

The vertical gradient (G<sub>y</sub> is approximated by the convolution of image 'I' with kernel F<sub>y</sub>:  

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=F_y&space;=&space;\begin{bmatrix}&space;1&space;&&space;2&space;&&space;1\\&space;0&space;&&space;0&space;&&space;0&space;\\&space;-1&space;&&space;-2&space;&&space;-1&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?F_y&space;=&space;\begin{bmatrix}&space;1&space;&&space;2&space;&&space;1\\&space;0&space;&&space;0&space;&&space;0&space;\\&space;-1&space;&&space;-2&space;&&space;-1&space;\end{bmatrix}" title="F_y = \begin{bmatrix} 1 & 2 & 1\\ 0 & 0 & 0 \\ -1 & -2 & -1 \end{bmatrix}" /></a>  
</div>  

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=G_y&space;=&space;I&space;*&space;F_y" target="_blank"><img src="https://latex.codecogs.com/gif.latex?G_y&space;=&space;I&space;*&space;F_y" title="G_y = I * F_y" /></a>
</div>

The magnitude of the local gradient is computed as:  
  
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=|G|&space;=&space;\sqrt{{G_x}^2&space;&plus;&space;{G_y}^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?|G|&space;=&space;\sqrt{{G_x}^2&space;&plus;&space;{G_y}^2}" title="|G| = \sqrt{{G_x}^2 + {G_y}^2}" /></a>
</div>

And its direction is given by:
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\Theta&space;=&space;\tan^{-1}(G_y/G_x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\Theta&space;=&space;\tan^{-1}(G_y/G_x)" title="\Theta = \tan^{-1}(G_y/G_x)" /></a>
</div>

## References
1.  Sobel, I. (1990). An isotropic 3× 3 image gradient operator, Machine vision for three-dimensional scenes, 376-379.