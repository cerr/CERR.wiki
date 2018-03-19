The feature definitions are available in [IBSI](https://arxiv.org/pdf/1612.07003.pdf) section 4.6

## List of available features 

**1. Auto-correlation**

**2. JointAverage**

**3. ClusterProminence**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_8&space;=&space;\sum_i&space;\sum_j&space;((i-\mu)&plus;(j-\mu))^4&space;p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_8&space;=&space;\sum_i&space;\sum_j&space;((i-\mu)&plus;(j-\mu))^4&space;p(i,j)" title="f_8 = \sum_i \sum_j ((i-\mu)+(j-\mu))^4 p(i,j)" /></a>
</div>

**4. ClusterShade**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_7&space;=&space;\sum_i&space;\sum_j&space;((i-\mu)&plus;(j-\mu))^3&space;p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_7&space;=&space;\sum_i&space;\sum_j&space;((i-\mu)&plus;(j-\mu))^3&space;p(i,j)" title="f_7 = \sum_i \sum_j ((i-\mu)+(j-\mu))^3 p(i,j)" /></a>
</div>

**5. ClusterTendency**

**6. Contrast**

**7. Correlation**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_3&space;=&space;\frac{\sum_i&space;\sum_j&space;(i-\mu)(j-\mu)&space;p(i,j)}{\sigma^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_3&space;=&space;\frac{\sum_i&space;\sum_j&space;(i-\mu)(j-\mu)&space;p(i,j)}{\sigma^2}" title="f_3 = \frac{\sum_i \sum_j (i-\mu)(j-\mu) p(i,j)}{\sigma^2}" /></a>
</div>

**8. DifferenceAverage** 

**9. DifferenceEntropy**

**10. DifferenceVariance**

**11. Dissimilarity (Difference Average)**

**12. JointEnergy**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_1&space;=&space;\sum_i\sum_j&space;\{p(i,j)\}^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_1&space;=&space;\sum_i\sum_j&space;\{p(i,j)\}^2" title="f_1 = \sum_i\sum_j \{p(i,j)\}^2" /></a>
</div>

**13. JointEntropy**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_2&space;=&space;-\sum_i&space;\sum_j&space;p(i,j)&space;\log_2(p(i,j))&space;\&space;or&space;\&space;0&space;\&space;if&space;\&space;p(i,j)=0." target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_2&space;=&space;-\sum_i&space;\sum_j&space;p(i,j)&space;\log_2(p(i,j))&space;\&space;or&space;\&space;0&space;\&space;if&space;\&space;p(i,j)=0." title="f_2 = -\sum_i \sum_j p(i,j) \log_2(p(i,j)) \ or \ 0 \ if \ p(i,j)=0." /></a>
</div>

**14. Inverse difference**

**15. Inverse difference moment **
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_5&space;=&space;{\frac{p(i,j)}{1&space;&plus;&space;(i-j)^2}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_4&space;=&space;{\frac{p(i,j)}{1&space;&plus;&space;(i-j)^2}}" title="f_5 = {\frac{p(i,j)}{1 + (i-j)^2}}" /></a>
</div>

**16. Informal Measure of Correlation (IMC) 1**

**17. Informal Measure of Correlation (IMC) 2**

**18. Inverse Difference Moment Normalized**

**19. Inverse Difference Normalized**

**20. Inverse Variance**

**21. Sum Average**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_6&space;=&space;\sum&space;_{i=2}^{2N_g}&space;i&space;p_{x&plus;y}(i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_6&space;=&space;\sum&space;_{i=2}^{2N_g}&space;i&space;p_{x&plus;y}(i)" title="f_6 = \sum _{i=2}^{2N_g} i p_{x+y}(i)" /></a>
</div>

**22. Sum Entropy**

**23. Sum Variance**

**24. Haralick Correlation**

**25. Joint Maximum**

**26. Joint Variance**

where <a href="https://www.codecogs.com/eqnedit.php?latex=\mu_t" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_t" title="\mu_t" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\sigma_t" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma_t" title="\sigma_t" /></a> are the mean and standard deviation of the row (or column, due to symmetry) sums.


## Calculation details
Let `scan3M` be the scan matrix and `mask3M` be the binary mask for the ROI. In order to quantize the scan matrix, the `imquantize_cerr` function is used as follows:
````
quantizedM = imquantize_cerr(scan3M,numGrLevels, minIntensity,maxIntensity);
````
where `numGrLevels`, `minIntensity`, `maxIntensity` are the number of gray levels, minimum and maximum intensity respectively. `scan3M` can be 3-d or 2-d matrix. 

`NaN` values are assigned to the voxels that are outside the region of interest (ROI) to exclude them from calculation.
````
quantizedM (~mask3M) = NaN;
````
Now, let's build the co-occurrence matrix. The directional offsets can be obtained using the `getOffsets` function. The input argument to this function tells it to return 3-d or 2-d directional offsets. 13 offsets are computed for 3-d whereas 4 offsets are computed for the 2-d directionality based on the distance criteria of 1 voxel. Currently, the `getOffsets` function returns the directional offsets only for the distance criteria of 1 (immediate neighbors). In order to use the distance criteria other than 1, the user will have to provide the appropriate offsets.
````
dirFlag = 1; % 1: 3-d, 2: 2-d
offsetsM = getOffsets(dirFlag);
````
The co-occurrence matrix can be built separately or combined for each directional offset. The `cooccurType` argument to the `calcCooccur` function controls this.
````
cooccurType = 1; % 1: combine, 2: separate GLCMs
````
The co-occurrence matrix is computed as follows:
````
cooccurM = calcCooccur(quantizedM, offsetsM, numGrLevels, cooccurType);
````
cooccurM is of size `(numGrLevels*numGrLevels) x 1` for `cooccurType = 1`,
or `(numGrLevels*numGrLevels) x size(offsetsM,1)` for `cooccurType = 2`, i.e. each column containing cooccurrence matrix for a row of offsetsM. Note that in both the cases, vectorized co-occurrence matrix is returned.

Finally, the scalar features from the GLCM matrix are obtained as follows:

````
featureS = cooccurToScalarFeatures(cooccurM, flagS);
````

## Examples
The Haralick (GLCM) features can be computed from (i) Scan and Structure stored within CERR's planC data structure and  (ii) Scan and Mask (binary) defining the ROI. Following examples demonstrate both these types of calculations:
* GLCM features for Scan and Structure stored in CERR's planC
````
````
* GLCM features for a scan matrix and a binary mask defining the ROI
````
````
