These features contain information about image textural characteristics like homogeneity, gray-tone linear dependencies, contrast, number and nature of boundaries present, and the complexity of the image [ [[1|Haralick-texture-features#Haralickref]] ]. 

## List of available features 
The following Haralick textures are available in CERR, as defined in [ [[1|Haralick-texture-features#Haralickref]] ]:

**1. Energy**  

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_1&space;=&space;\sum_i\sum_j&space;\{p(i,j)\}^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_1&space;=&space;\sum_i\sum_j&space;\{p(i,j)\}^2" title="f_1 = \sum_i\sum_j \{p(i,j)\}^2" /></a>
</div>

**2. Entropy**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_9&space;=&space;\sum&space;_i&space;\sum_j&space;-p(i,j)&space;\log(p(i,j)&space;or&space;0&space;if&space;p(i,j)=&space0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_9&space;=&space;\sum&space;_i&space;\sum_j&space;p(i,j)&space;\log(p(i,j)" title="f_9 = \sum _i \sum_j p(i,j) \log(p(i,j)" /></a>
</div>

**2. Contrast**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_2&space;=&space;\sum_{n=0}^{N_g-1}&space;n^2&space;\{\sum&space;_{i=1}^{N_g}{\sum&space;_{j=1}^{N_g}}_{|i-j|=n}&space;p(i,j)\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_2&space;=&space;\sum_{n=0}^{N_g-1}&space;n^2&space;\{\sum&space;_{i=1}^{N_g}{\sum&space;_{j=1}^{N_g}}_{|i-j|=n}&space;p(i,j)\}" title="f_2 = \sum_{n=0}^{N_g-1} n^2 \{\sum _{i=1}^{N_g}{\sum _{j=1}^{N_g}}_{|i-j|=n} p(i,j)\}" /></a>
</div>

**3. Correlation**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_3&space;=&space;\frac{\sum&space;_i&space;\sum&space;_j&space;(ij)&space;p(i,j)&space;-&space;\mu_x&space;\mu_y}&space;{\sigma_x\sigma_y}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_3&space;=&space;\frac{\sum&space;_i&space;\sum&space;_j&space;(ij)&space;p(i,j)&space;-&space;\mu_x&space;\mu_y}&space;{\sigma_x\sigma_y}" title="f_3 = \frac{\sum _i \sum _j (ij) p(i,j) - \mu_x \mu_y} {\sigma_x\sigma_y}" /></a>
</div>  

**4. Sum of squares**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_4&space;=&space;\sum&space;_i&space;\sum&space;_j&space;(i-\mu)^2&space;p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_4&space;=&space;\sum&space;_i&space;\sum&space;_j&space;(i-\mu)^2&space;p(i,j)" title="f_4 = \sum _i \sum _j (i-\mu)^2 p(i,j)" /></a>
</di  v>

**5 .Inverse difference moment**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_5&space;=&space;{\frac{p(i,j)}{1&space;&plus;&space;(i-j)^2}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_5&space;=&space;{\frac{p(i,j)}{1&space;&plus;&space;(i-j)^2}}" title="f_5 = {\frac{p(i,j)}{1 + (i-j)^2}}" /></a>
</div>

**6. Sum average**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_6&space;=&space;\sum&space;_{i=2}^{2N_g}&space;i&space;p_{x&plus;y}(i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_6&space;=&space;\sum&space;_{i=2}^{2N_g}&space;i&space;p_{x&plus;y}(i)" title="f_6 = \sum _{i=2}^{2N_g} i p_{x+y}(i)" /></a>
</div>

**7. Sum variance**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_7&space;=&space;\sum&space;_{i=2}^{2N_g}&space;(i&space;-&space;f_8)^2&space;p_{x&plus;y}(i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_7&space;=&space;\sum&space;_{i=2}^{2N_g}&space;(i&space;-&space;f_8)^2&space;p_{x&plus;y}(i)" title="f_7 = \sum _{i=2}^{2N_g} (i - f_8)^2 p_{x+y}(i)" /></a>
</div>

**8. Sum entropy**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_8&space;=&space;\sum&space;_{i=2}^{2N_g}&space;p_{x&plus;y}(i)&space;\log(p_{x&plus;y}(i))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_8&space;=&space;\sum&space;_{i=2}^{2N_g}&space;p_{x&plus;y}(i)&space;\log(p_{x&plus;y}(i))" title="f_8 = \sum _{i=2}^{2N_g} p_{x+y}(i) \log(p_{x+y}(i))" /></a>
</div>



**10. Difference variance**


<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_{10}&space;=&space;Variance&space;\&space;of\&space;p_{x-y}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_{10}&space;=&space;Variance&space;\&space;of\&space;p_{x-y}" title="f_{10} = Variance \ of\ p_{x-y}\\" /></a>
</div>


**11. Difference entropy**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_{11}&space;=&space;-\sum&space;_{i=0}^{N_g&space;-&space;1}p_{x-y}(i)&space;\log(p_{x-y}(i))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_{11}&space;=&space;-\sum&space;_{i=0}^{N_g&space;-&space;1}p_{x-y}(i)&space;\log(p_{x-y}(i))" title="f_{11} = -\sum _{i=0}^{N_g - 1}p_{x-y}(i) \log(p_{x-y}(i))" /></a>
</div>

**12., 13. Information measures of correlation**

<a href="https://www.codecogs.com/eqnedit.php?latex=f_{12}&space;=&space;\frac{HXY&space;-&space;HXY1}{\max(HX,HY)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_{12}&space;=&space;\frac{HXY&space;-&space;HXY1}{\max(HX,HY)}" title="f_{12} = \frac{HXY - HXY1}{\max(HX,HY)}\\" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=f_{13}&space;=&space;\[1&space;-&space;\exp\{-2(HXY2&space;-&space;HXY)\}\]^{1/2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_{13}&space;=&space;\[1&space;-&space;\exp\{-2(HXY2&space;-&space;HXY)\}\]^{1/2}" title="f_{13} = \[1 - \exp\{-2(HXY2 - HXY)\}\]^{1/2}" /></a>

Where

<a href="https://www.codecogs.com/eqnedit.php?latex=HXY&space;=&space;-\sum&space;_i&space;\sum_j&space;p(i,j)&space;\log(p(i,j))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?HXY&space;=&space;-\sum&space;_i&space;\sum_j&space;p(i,j)&space;\log(p(i,j))" title="HXY = -\sum _i \sum_j p(i,j) \log(p(i,j))\\" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=HXY1&space;=&space;-\sum&space;_i&space;\sum_j&space;p(i,j)&space;\log(p_x(i)p_y(j))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?HXY1&space;=&space;-\sum&space;_i&space;\sum_j&space;p(i,j)&space;\log(p_x(i)p_y(j))" title="HXY1 = -\sum _i \sum_j p(i,j) \log(p_x(i)p_y(j))" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=HXY2&space;=&space;-\sum&space;_i&space;\sum_j&space;p_x(i)p_y(j)&space;\log(p_x(i)p_y(j))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?HXY2&space;=&space;-\sum&space;_i&space;\sum_j&space;p_x(i)p_y(j)&space;\log(p_x(i)p_y(j))" title="HXY2 = -\sum _i \sum_j p_x(i)p_y(j) \log(p_x(i)p_y(j))" /></a>
</div>

**14. Maximal correlation coefficient**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_{14}&space;=&space;(Second&space;\&space;largest&space;\&space;eigenvalue&space;\&space;of&space;\&space;Q)^{1/2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_{14}&space;=&space;(Second&space;\&space;largest&space;\&space;eigenvalue&space;\&space;of&space;\&space;Q)^{1/2}" title="f_{14} = (Second \ largest \ eigenvalue \ of \ Q)^{1/2}" /></a>

Where

<a href="https://www.codecogs.com/eqnedit.php?latex=Q(i,j)&space;=&space;\frac{\sum_k&space;p(i,k)p(j,k)}{p_x(i)p_y(k)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Q(i,j)&space;=&space;\frac{\sum_k&space;p(i,k)p(j,k)}{p_x(i)p_y(k)}" title="Q(i,j) = \frac{\sum_k p(i,k)p(j,k)}{p_x(i)p_y(k)}" /></a>
</div>

## Notation

<a href="https://www.codecogs.com/eqnedit.php?latex=p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(i,j)" title="p(i,j)" /></a>   :  (i,j)<sup>th</sup> entry in a normalized Gray-Level Co-Occurrence Matrix (GLCM). The GLCM records the distribution of co-occurring intensities at a specified offset between pixels.

<a href="https://www.codecogs.com/eqnedit.php?latex=p_x(i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_x(i)" title="p_x(i)" /></a>  : i<sup>th</sup> entry in the marginal-probability matrix obtained by summing the rows of p(i,j),
<a href="https://www.codecogs.com/eqnedit.php?latex=p_x(i)=&space;\sum_{j=1}^{N_g}&space;P(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_x(i)=&space;\sum_{j=1}^{N_g}&space;p(i,j)" title="p_x(i)= \sum_{j=1}^{N_g} p(i,j)" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\sum_{i=1}^{N_g}p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum_{i=1}^{N_g}p(i,j)" title="\sum_{i=1}^{N_g}p(i,j)" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=N_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_g" title="N_g" /></a>    :  Number of distinct gray levels in the quantizedimage.

<a href="https://www.codecogs.com/eqnedit.php?latex=p_{x&plus;y}(k)=&space;\sum_{i=1}^{N_g}&space;{\sum_{j=1}^{N_g}}_{i&plus;j=k}&space;p(i,j),&space;\&space;\&space;k&space;=2,3,...,2N_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_{x&plus;y}(k)=&space;\sum_{i=1}^{N_g}&space;{\sum_{j=1}^{N_g}}_{i&plus;j=k}&space;p(i,j),&space;\&space;\&space;k&space;=2,3,...,2N_g" title="p_{x+y}(k)= \sum_{i=1}^{N_g} {\sum_{j=1}^{N_g}}_{i+j=k} p(i,j), \ \ k =2,3,...,2N_g" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=p_{x-y}(k)=&space;\sum_{i=1}^{N_g}&space;{\sum_{j=1}^{N_g}}_{|i-j|=k}&space;P(i,j),&space;\&space;\&space;k&space;=0,1,...,N_g-1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_{x-y}(k)=&space;\sum_{i=1}^{N_g}&space;{\sum_{j=1}^{N_g}}_{|i-j|=k}&space;P(i,j),&space;\&space;\&space;k&space;=0,1,...,N_g-1" title="p_{x-y}(k)= \sum_{i=1}^{N_g} {\sum_{j=1}^{N_g}}_{|i-j|=k} p(i,j), \ \ k =0,1,...,N_g-1" /></a>


***

## Notes on implementation

* CERR uses array indexing to speed up texture calculation, resulting in computation times that are competitive with the ITK library. This implementation also works with multiple CPUs, and the computation time can be further reduced by using multiple processor threads.

* Texture computation depends on several parameters: (1) directionality, (2) image quantization,
(3) patch-size defining the neighborhood, (4) handling of edge voxels within the region of interest, (5) averaging co-occurrence matrix vs. texture features across different directions etc. CERR provides a graphical user interface to input these parameters, and visualize their impact on the resulting texture maps. 

* CERR uses Texture Volume Histograms to reduce the Haralick texture maps into scalar features. This lets users make use of the entire distribution of texture values within the region of interest, rather than using just the mean and the standard deviations. 


***

## References  <a name="Haralickref"></a> 
1. Haralick, Robert M., and Karthikeyan Shanmugam. "Textural features for image classification." IEEE Transactions on systems, man, and cybernetics 6 (1973).