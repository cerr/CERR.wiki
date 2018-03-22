The feature definitions are available in [IBSI section 4.6](https://arxiv.org/pdf/1612.07003.pdf#section.4.6)

## List of available features 

**1. Auto-correlation**
([Aerts et al, 2014](https://www.nature.com/articles/ncomms5006)) is a measure of the magnitude of the fineness and coarseness of texture.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{ij\&space;p(i,j)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{ij\&space;p(i,j)}" title="\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{ij\ p(i,j)}" /></a>
</div>
<br>

**2. Joint Average**
(Unser, 1986) is the grey level weighted sum of joint probabilities.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;{ip(i,j)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;{ip(i,j)}" title="\sum^{N_g}_{i=1}\sum^{N_g}_{j=1} {ip(i,j)}" /></a>
</div>
<br>

**3. Cluster Prominence**
measure asymmetry of the GLCM. Higher value indicates more asymmetry whereas a lower value indicates peak of the distribution centered around the mean.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;((i-\mu)&plus;(j-\mu))^4&space;p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;((i-\mu)&plus;(j-\mu))^4&space;p(i,j)" title="\sum^{N_g}_{i=1}\sum^{N_g}_{j=1} ((i-\mu)+(j-\mu))^4 p(i,j)" /></a>
</div>
<br>

**4. Cluster Shade**
measures skewness of the GLCM matrix and is believed to gauge the perceptual concepts of uniformity. Higher value indicates asymmetry.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;((i-\mu)&plus;(j-\mu))^3&space;p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;((i-\mu)&plus;(j-\mu))^3&space;p(i,j)" title="\sum^{N_g}_{i=1}\sum^{N_g}_{j=1} ((i-\mu)+(j-\mu))^3 p(i,j)" /></a>
</div>
<br>

**5. Cluster Tendency**
is a measure of groupings of voxels with similar gray-level values.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;((i-\mu)&plus;(j-\mu))^2&space;p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;((i-\mu)&plus;(j-\mu))^2&space;p(i,j)" title="\sum^{N_g}_{i=1}\sum^{N_g}_{j=1} ((i-\mu)+(j-\mu))^2 p(i,j)" /></a>
</div>
<br>

**6. Contrast**
is a measure of the local variations presented in an image. This measure of contrast favors contributions from p(i, j) away from the diagonal. It is highly correlated with the difference between the highest and the lowest values of a continuous set of pixels. If there is a large amount of variation in an image, the contrast will be high.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{(i-j)^2p(i,j)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{(i-j)^2p(i,j)}" title="\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{(i-j)^2p(i,j)}" /></a>
</div>
<br>

**7. Correlation**
measures the linear dependency of gray levels on those of neighboring pixels or specified points. It indicates local gray-level dependency on the texture image; higher values can be obtained for similar gray-level regions.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;(i-\mu)(j-\mu)&space;p(i,j)}{\sigma^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;(i-\mu)(j-\mu)&space;p(i,j)}{\sigma^2}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_g}_{j=1} (i-\mu)(j-\mu) p(i,j)}{\sigma^2}" /></a>
</div>
<br>

**8. Difference Entropy**
measures the disorder related to the gray level difference distribution of the image.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g-1}_{k=0}{p_{x-y}(k)\log_2\big(p_{x-y}(k)&plus;\epsilon\big)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g-1}_{k=0}{p_{x-y}(k)\log_2\big(p_{x-y}(k)&plus;\epsilon\big)}" title="\sum^{N_g-1}_{k=0}{p_{x-y}(k)\log_2\big(p_{x-y}(k)+\epsilon\big)}" /></a>
</div>
<br>

**9. Dissimilarity (Difference Average)**
measures the mean of the gray level difference distribution of the image
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g-1}_{k=0}{kp_{x-y}(k)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g-1}_{k=0}{kp_{x-y}(k)}" title="\sum^{N_g-1}_{k=0}{kp_{x-y}(k)}" /></a>
</div>
<br>

**10. Difference Variance**
is a measure of heterogeneity that places higher weights on differing intensity level pairs that deviate more from the mean.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g-1}_{k=0}{(k-{Difference\&space;Average})^2p_{x-y}(k)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g-1}_{k=0}{(k-{Difference\&space;Average})^2p_{x-y}(k)}" title="\sum^{N_g-1}_{k=0}{(k-{Difference\ Average})^2p_{x-y}(k)}" /></a>
</div>
<br>

**11. Joint Energy**
is a measure of homogeneity of an image. A homogeneous scene will contain only a few gray levels, so that GLCM will have a few but relatively high values of p(i, j). Thus, the sum of squares will be high. It is the monotonic gray-level transition; higher values indicate textural uniformity. Therefore, when the image is homogeneous, the Energy feature will have high values.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;\{p(i,j)\}^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;\{p(i,j)\}^2" title="\sum^{N_g}_{i=1}\sum^{N_g}_{j=1} \{p(i,j)\}^2" /></a>
</div>
<br>

**12. Joint Entropy**
measures the randomness of the image texture (intensity distribution). Entropy is the highest when all the probabilities p(i, j) are equal, and smaller when the entries in p(i, j) are unequal. Therefore, a homogeneous image will result in a lower entropy value, while an inhomogeneous (heterogeneous) region will result in a higher entropy value.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=-\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;p(i,j)&space;\log_2(p(i,j))&space;\&space;or&space;\&space;0&space;\&space;if&space;\&space;p(i,j)=0." target="_blank"><img src="https://latex.codecogs.com/gif.latex?-\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;p(i,j)&space;\log_2(p(i,j))&space;\&space;or&space;\&space;0&space;\&space;if&space;\&space;p(i,j)=0." title="-\sum^{N_g}_{i=1}\sum^{N_g}_{j=1} p(i,j) \log_2(p(i,j)) \ or \ 0 \ if \ p(i,j)=0." /></a>
</div>
<br>

**13. Inverse Difference**
is a measure of local homogeneity of an image. Higher value indicates more homogeneous image.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{&space;\frac{p(i,j)}{1&plus;|i-j|}&space;}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{&space;\frac{p(i,j)}{1&plus;|i-j|}&space;}" title="\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{ \frac{p(i,j)}{1+|i-j|} }" /></a>
</div>
<br>

**14. Inverse Difference Moment**
measures the local homogeneity of an image. The incidence of co-occurrence of pixel pairs is enhanced when they are close in gray-scale value and thus increases the IDM value. Because of the weighting factor 1/(1 + (i − j)^2), it will get small contributions from inhomogeneous areas i ≠ j. The result is a low IDM value for inhomogeneous images, and a relatively higher value for homogeneous images.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\displaystyle\sum^{N_g}_{j=1}{&space;\frac{p(i,j)}{1&plus;|i-j|^2}&space;}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\displaystyle\sum^{N_g}_{j=1}{&space;\frac{p(i,j)}{1&plus;|i-j|^2}&space;}" title="\sum^{N_g}_{i=1}\displaystyle\sum^{N_g}_{j=1}{ \frac{p(i,j)}{1+|i-j|^2} }" /></a>
</div>
<br>

**15. Informal Measure of Correlation (IMC) 1**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{HXY-HXY1}{\max\{HX,HY\}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{HXY-HXY1}{\max\{HX,HY\}}" title="\frac{HXY-HXY1}{\max\{HX,HY\}}" /></a></div>
<br>

**16. Informal Measure of Correlation (IMC) 2**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sqrt{1-e^{-2(HXY2-HXY)}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sqrt{1-e^{-2(HXY2-HXY)}}" title="\sqrt{1-e^{-2(HXY2-HXY)}}" /></a>
</div>
<br>

**17. Inverse Difference Moment Normalized**
Like Inverse Difference Moment, but the difference between the neighboring intensity values is normalized by the total number of discrete intensity values.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;{&space;\frac{p(i,j)}{1&plus;\left(\frac{|i-j|^2}{N_g^2}\right)}&space;}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;{&space;\frac{p(i,j)}{1&plus;\left(\frac{|i-j|^2}{N_g^2}\right)}&space;}" title="\sum^{N_g}_{i=1}\sum^{N_g}_{j=1} { \frac{p(i,j)}{1+\left(\frac{|i-j|^2}{N_g^2}\right)} }" /></a>
</div>
<br>

**18. Inverse Difference Normalized**
Like Inverse Difference, but the difference between the neighboring intensity values is normalized by the total number of discrete intensity values.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;{&space;\frac{p(i,j)}{1&plus;\left(\frac{|i-j|}{N_g}\right)}&space;}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}&space;{&space;\frac{p(i,j)}{1&plus;\left(\frac{|i-j|}{N_g}\right)}&space;}" title="\sum^{N_g}_{i=1}\sum^{N_g}_{j=1} { \frac{p(i,j)}{1+\left(\frac{|i-j|}{N_g}\right)} }" /></a>
</div>
<br>

**19. Inverse Variance**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{\frac{p(i,j)}{|i-j|^2}},&space;i&space;\neq&space;j" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{\frac{p(i,j)}{|i-j|^2}},&space;i&space;\neq&space;j" title="\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{\frac{p(i,j)}{|i-j|^2}}, i \neq j" /></a>
</div>
<br>

**20. Sum Average**
measures the mean of the gray level sum distribution of the image.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{2N_g}_{k=2}{p_{x&plus;y}(k)k}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{2N_g}_{k=2}{p_{x&plus;y}(k)k}" title="\sum^{2N_g}_{k=2}{p_{x+y}(k)k}" /></a>
</div>
<br>

**21. Sum Entropy**
measures the disorder related to the gray level sum distribution of the image.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{2N_g}_{k=2}{p_{x&plus;y}(k)\log_2\big(p_{x&plus;y}(k)&plus;\epsilon\big)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{2N_g}_{k=2}{p_{x&plus;y}(k)\log_2\big(p_{x&plus;y}(k)&plus;\epsilon\big)}" title="\sum^{2N_g}_{k=2}{p_{x+y}(k)\log_2\big(p_{x+y}(k)+\epsilon\big)}" /></a>
</div>
<br>

**22. Sum Variance**
measures the dispersion (with regard to the mean) of the gray level sum distribution of the image
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{2N_g}_{k=2}{(k-SA)^2p_{x&plus;y}(k)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{2N_g}_{k=2}{(k-SA)^2p_{x&plus;y}(k)}" title="\sum^{2N_g}_{k=2}{(k-SA)^2p_{x+y}(k)}" /></a>
</div>
<br>

**23. Haralick Correlation**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum_i&space;\sum_j&space;(ij)&space;p(i,j)&space;-&space;\mu^2}{\sigma^2}&space;\\" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum_i&space;\sum_j&space;(ij)&space;p(i,j)&space;-&space;\mu^2}{\sigma^2}&space;\\" title="\frac{\sum_i \sum_j (ij) p(i,j) - \mu^2}{\sigma^2} \\" /></a>
</div>
<br>

**24. Joint Maximum**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=max(p(i,j))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?max(p(i,j))" title="max(p(i,j))" /></a>
</div>
<br>

**25. Joint Variance**
refers to the gray-level variability of the pixel pairs and is a measurement of heterogeneity. Variance increases when the gray-scale values differ from their means. Unlike contrast, variance has no spatial frequency. Although a high variance is suggestive of a high contrast value, the converse relationship does not apply.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex={\sum_i&space;\sum_j&space;(i-\mu)^2p(i,j)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?{\sum_i&space;\sum_j&space;(i-\mu)^2p(i,j)}" title="{\sum_i \sum_j (i-\mu)^2p(i,j)}" /></a>
</div>
<br>

where 

<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\textbf{P}(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textbf{P}(i,j)" title="\textbf{P}(i,j)" align="middle"/></a> is the Co-occurrence matrix.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{\sum{\textbf{P}(i,j)}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{\sum{\textbf{P}(i,j)}}" title="p(i,j) = \frac{\textbf{P}(i,j)}{\sum{\textbf{P}(i,j)}}" align="middle"/></a> is the normalized co-occurence matrix.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_g" title="N_g" align="middle"/></a> is the number of gray levels
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=p_x(i)&space;=&space;\sum^{N_g}_{j=1}{P(i,j)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_x(i)&space;=&space;\sum^{N_g}_{j=1}{P(i,j)}" title="p_x(i) = \sum^{N_g}_{j=1}{P(i,j)}" align="middle"/> </a> is the marginal row probabilities
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=p_y(j)&space;=&space;\sum^{N_g}_{i=1}{P(i,j)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_y(j)&space;=&space;\sum^{N_g}_{i=1}{P(i,j)}" title="p_y(j) = \sum^{N_g}_{i=1}{P(i,j)}" align="middle"/></a> is the marginal column probabilities
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\mu&space;=&space;\mu_x&space;=&space;\mu_y&space;=&space;\displaystyle\sum^{N_g}_{i=1}{p_x(i)i}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu&space;=&space;\mu_x&space;=&space;\mu_y&space;=&space;\displaystyle\sum^{N_g}_{i=1}{p_x(i)i}" title="\mu = \mu_x = \mu_y = \displaystyle\sum^{N_g}_{i=1}{p_x(i)i}" align="middle"/></a> is the mean gray level intensity  of <a href="https://www.codecogs.com/eqnedit.php?latex=p_x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_x" title="p_x" align="middle"/></a>
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\sigma&space;=&space;\sigma_x&space;=&space;\sigma_y" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma&space;=&space;\sigma_x&space;=&space;\sigma_y" title="\sigma = \sigma_x = \sigma_y" align="middle"/></a> is the standard deviation of <a href="https://www.codecogs.com/eqnedit.php?latex=p_x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_x" title="p_x" align="middle"/></a>
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=p_{x&plus;y}(k)&space;=&space;\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)},\text{&space;where&space;}i&plus;j=k,\text{&space;and&space;}k=2,3,\dots,2N_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_{x&plus;y}(k)&space;=&space;\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)},\text{&space;where&space;}i&plus;j=k,\text{&space;and&space;}k=2,3,\dots,2N_g" title="p_{x+y}(k) = \sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)},\text{ where }i+j=k,\text{ and }k=2,3,\dots,2N_g" /></a>
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=p_{x-y}(k)&space;=&space;\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)},\text{&space;where&space;}|i-j|=k,\text{&space;and&space;}k=0,1,\dots,N_g-1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_{x-y}(k)&space;=&space;\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)},\text{&space;where&space;}|i-j|=k,\text{&space;and&space;}k=0,1,\dots,N_g-1" title="p_{x-y}(k) = \sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)},\text{ where }|i-j|=k,\text{ and }k=0,1,\dots,N_g-1" /></a>
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=HX&space;=&space;-\sum^{N_g}_{i=1}{p_x(i)\log_2\big(p_x(i)&plus;\epsilon\big)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?HX&space;=&space;-\sum^{N_g}_{i=1}{p_x(i)\log_2\big(p_x(i)&plus;\epsilon\big)}" title="HX = -\sum^{N_g}_{i=1}{p_x(i)\log_2\big(p_x(i)+\epsilon\big)}" /></a>
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=HY&space;=&space;-\sum^{N_g}_{j=1}{p_y(j)\log_2\big(p_y(j)&plus;\epsilon\big)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?HY&space;=&space;-\sum^{N_g}_{j=1}{p_y(j)\log_2\big(p_y(j)&plus;\epsilon\big)}" title="HY = -\sum^{N_g}_{j=1}{p_y(j)\log_2\big(p_y(j)+\epsilon\big)}" /></a>
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=HXY&space;=&space;-\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)\log_2\big(p(i,j)&plus;\epsilon\big)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?HXY&space;=&space;-\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)\log_2\big(p(i,j)&plus;\epsilon\big)}" title="HXY = -\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)\log_2\big(p(i,j)+\epsilon\big)}" /></a>
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=HXY1&space;=&space;-\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)\log_2\big(p_x(i)p_y(j)&plus;\epsilon\big)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?HXY1&space;=&space;-\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)\log_2\big(p_x(i)p_y(j)&plus;\epsilon\big)}" title="HXY1 = -\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p(i,j)\log_2\big(p_x(i)p_y(j)+\epsilon\big)}" /></a>
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=HXY2&space;=&space;-\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p_x(i)p_y(j)\log_2\big(p_x(i)p_y(j)&plus;\epsilon\big)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?HXY2&space;=&space;-\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p_x(i)p_y(j)\log_2\big(p_x(i)p_y(j)&plus;\epsilon\big)}" title="HXY2 = -\sum^{N_g}_{i=1}\sum^{N_g}_{j=1}{p_x(i)p_y(j)\log_2\big(p_x(i)p_y(j)+\epsilon\big)}" /></a>
<br>

## Calculation details
Let `scan3M` be the scan matrix and `mask3M` be the binary mask for the ROI. In order to quantize the scan matrix, the `imquantize_cerr` function is used as follows:
```` matlab
quantizedM = imquantize_cerr(scan3M,numGrLevels, minIntensity,maxIntensity);
````
where `numGrLevels`, `minIntensity`, `maxIntensity` are the number of gray levels, minimum and maximum intensity respectively. `scan3M` can be 3-d or 2-d matrix. 

`NaN` values are assigned to the voxels that are outside the region of interest (ROI) to exclude them from calculation.
```` matlab
quantizedM (~mask3M) = NaN;
````
Now, let's build the co-occurrence matrix. The directional offsets can be obtained using the `getOffsets` function. The input argument to this function tells it to return 3-d or 2-d directional offsets. 13 offsets are computed for 3-d whereas 4 offsets are computed for the 2-d directionality based on the distance criteria of 1 voxel. Currently, the `getOffsets` function returns the directional offsets only for the distance criteria of 1 (immediate neighbors). In order to use the distance criteria other than 1, the user will have to provide the appropriate offsets.
```` matlab
dirFlag = 1; % 1: 3-d, 2: 2-d
offsetsM = getOffsets(dirFlag);
````
The co-occurrence matrix can be built separately or combined for each directional offset. The `cooccurType` argument to the `calcCooccur` function controls this.
```` matlab
cooccurType = 1; % 1: combine, 2: separate GLCMs
````
The co-occurrence matrix is computed as follows:
```` matlab
cooccurM = calcCooccur(quantizedM, offsetsM, numGrLevels, cooccurType);
````
cooccurM is of size `(numGrLevels*numGrLevels) x 1` for `cooccurType = 1`,
or `(numGrLevels*numGrLevels) x size(offsetsM,1)` for `cooccurType = 2`, i.e. each column containing cooccurrence matrix for a row of offsetsM. Note that in both the cases, vectorized co-occurrence matrix is returned.

Generate flags for individual features
````
glcmFeatC = {'energy',    'jointEntropy',    'jointMax',    'jointAvg',    'jointVar',    'contrast',...
    'invDiffMoment',    'sumAvg',   'corr',    'clustShade',    'clustProm',...
    'haralickCorr',    'invDiffMomNorm',    'invDiff',    'invDiffNorm',    'invVar',...
    'dissimilarity',    'diffEntropy',    'diffVar',    'diffAvg',    'sumVar',...
    'sumEntropy',    'clustTendency',    'autoCorr',    'firstInfCorr',    'secondInfCorr'};
glcmFlagS = cell2struct(num2cell(ones(size(glcmFeatC))),glcmFeatC,2);
````

Finally, the scalar features from the GLCM matrix are obtained as follows:

```` matlab
featureS = cooccurToScalarFeatures(cooccurM, flagS);
````

For `cooccurType = 2;`, i.e. separate feature calculation per direction, the final feature can be obtained by combining the directional features using the following: average, maximum, minimum, standard deviation and mean absolute deviation. For example, to use the average from all directions:

```` matlab
featureReduceType = 'avg';
featureAvgS = reduceDirFeatures(featureS ,featureReduceType );
````

## Example
The Haralick (GLCM) features can be computed from (i) Scan and Structure stored within CERR's planC data structure and  (ii) Scan and Mask (binary) defining the ROI. Following examples demonstrate accessing the scan and the label masks from CERR's planC object:

````
% Access the planC object
global planC

% Define the structure index
structNum = 1;

% Define the scan index
scanNum = 1;

% Get scan and binary label mask
[rasterSegments, planC, isError] = getRasterSegments(structNum,planC);
[mask3M, uniqueSlices] = rasterToMask(rasterSegments, scanNum, planC);
scan3M = getScanArray(planC{indexS.scan}(scanNum));
scan3M = double(scan3M) - ...
    planC{indexS.scan}(scanNum).scanInfo(1).CTOffset;

````
