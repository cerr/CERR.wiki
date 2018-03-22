The feature definitions are available in [IBSI section 4.11](https://arxiv.org/pdf/1612.07003.pdf#section.4.11)

## List of available features 

**1. Low dependence emphasis (lde)**
emphasizes low neighboring grey level dependence counts. A higher value indicates smaller dependence and less homogeneous textures.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" /></a>
</div>
<br>

**2. High dependence emphasis (hde)**
emphasizes high neighboring grey level dependence counts. A higher value indicates larger dependence and more homogeneous textures.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" /></a>
</div>
<br>

**3. Low grey level count emphasis (lgce)**
grey level analogue to low dependence emphasis . Instead of low neighboring grey level dependence counts, low grey levels are emphasized. A higher value indicates a greater concentration of low gray-level values in the image.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" /></a>
</div>
<br>

**4. High grey level count emphasis (hgce)**
is  a  grey  level  analogue  to high  dependence emphasis. The feature emphasizes high grey levels. A higher value indicates a greater concentration of high gray-level values in the image.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" /></a>
</div>
<br>

**5. Low dependence low grey level emphasis (ldlge)**
emphasizes neighboring grey level dependence counts in the upper left quadrant of the NGLDM, where low dependence counts and low grey levels are located. Measures the joint distribution of small dependence with lower gray-level values.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" /></a>
</div>
<br>

**6. Low dependence high grey level emphasis (ldhge)**
emphasises neighbouring grey level dependence counts in the lower left quadrant of the NGLDM, where low dependence counts and high grey levels are located. Measures the joint distribution of small dependence with higher gray-level values.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" /></a>
</div>
<br>

**7. High dependence low grey level emphasis (hdlge)**
emphasizes  neighboring  grey  level  dependence  counts  in  the  upper  right quadrant of the NGLDM, where high dependence counts and low grey levels are located. Measures the joint distribution of large dependence with lower gray-level values.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" /></a>
</div>
<br>

**8. High dependence high grey level emphasis (hdhge)**
emphasizes neighboring grey level dependence counts in the lower right quadrant of the NGLDM, where high dependence
counts and high grey levels are located. Measures the joint distribution of large dependence with higher gray-level values.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" /></a>
</div>
<br>

**9. Grey level non-uniformity (gln)**
measures the distribution of neighboring grey level dependence counts over the grey values. The feature value is low when dependence counts are equally distributed along grey levels. A lower value correlates with a greater similarity in intensity values.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\left(\sum^{N_d}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\left(\sum^{N_d}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" title="\frac{\sum^{N_g}_{i=1}\left(\sum^{N_d}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" /></a>
</div>
<br>

**10. Grey level non-uniformity normalized (glnNorm)**
normalized version of the grey level non-uniformity feature. It is mathematically equivalent to the First Order Uniformity. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\left(\sum^{N_d}_{j=1}{\textbf{P}(i,j)}\right)^2}{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)}^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\left(\sum^{N_d}_{j=1}{\textbf{P}(i,j)}\right)^2}{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)}^2}" title="\frac{\sum^{N_g}_{i=1}\left(\sum^{N_d}_{j=1}{\textbf{P}(i,j)}\right)^2}{\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{\textbf{P}(i,j)}^2}" /></a>
</div>
<br>

**11. Dependence count non-uniformity (dcn)**
assesses the distribution of neighbouring grey level dependence counts over the different dependence counts. The feature value is low when dependence counts are equally distributed. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_d}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_d}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" title="\frac{\sum^{N_d}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" /></a>
</div>
<br>

**12. Dependence count non-uniformity normalised (dcnNorm)**
normalized version of the dependence count non-uniformity feature.  
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_d}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_d}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" title="\frac{\sum^{N_d}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" /></a>
</div>
<br>

**13. Dependence count percentage (dcp)**
assesses the fraction of the number of realized neighborhoods and the maximum  number  of  potential  neighborhoods. Dependence  count  percentage may  be  completely omitted as it evaluates to 1 when complete neighborhoods are not required,  as is the case under our definition.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{N_z}{N_p}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{N_z}{N_p}" title="\frac{N_z}{N_p}" /></a>
</div>
<br>

**14. Grey level variance (glv)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{p(i,j)(i&space;-&space;\mu)^2}&space;\text{,&space;where}&space;\mu&space;=&space;\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{ip(i,j)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{p(i,j)(i&space;-&space;\mu)^2}&space;\text{,&space;where}&space;\mu&space;=&space;\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{ip(i,j)}" title="\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{p(i,j)(i - \mu)^2} \text{, where} \mu = \displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{ip(i,j)}" /></a>
</div>
<br>

**15. Dependence count variance (dcv)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{p(i,j)(j&space;-&space;\mu)^2}&space;\text{,&space;where}&space;\mu&space;=&space;\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{jp(i,j)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{p(i,j)(j&space;-&space;\mu)^2}&space;\text{,&space;where}&space;\mu&space;=&space;\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{jp(i,j)}" title="\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{p(i,j)(j - \mu)^2} \text{, where} \mu = \displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{jp(i,j)}" /></a>
</div>
<br>

**16. Dependence count entropy (dcEntropy)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=-\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{p(i,j)\log_{2}(p(i,j)&plus;\epsilon)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?-\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{p(i,j)\log_{2}(p(i,j)&plus;\epsilon)}" title="-\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_d}_{j=1}{p(i,j)\log_{2}(p(i,j)+\epsilon)}" /></a>
</div>
<br>

**17. Dependence count energy (dcEnergy)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=-\displaystyle\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{p(i,j)^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?-\displaystyle\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{p(i,j)^2}" title="-\displaystyle\sum^{N_g}_{i=1}\sum^{N_d}_{j=1}{p(i,j)^2}" /></a>
</div>
<br>

where
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_g" title="N_g" align="middle"/></a> is the total number of gray levels in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_d" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_d" title="N_d" align="middle"/></a> is the number of dependency sizes in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_z" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_z" title="N_z" align="middle"/></a> is the number of dependency zones in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{N_z}" title="p(i,j) = \frac{\textbf{P}(i,j)}{N_z}" align="middle"/></a> is the normalized dependence matrix.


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
Number of voxels (required for run percentage calculation)
````
numVoxels = sum(~isnan(quantizedM(:)));
````
Now, let's build the neighborhood gray level dependence matrix (NGLDM). The NGLDM can be built using 2-d or 3-d neighborhoods and with various intensity difference thresholds. The `patchRadius3dV` and `imgDiffThresh` argument to the `calcNGLDM` function controls this.
```` matlab
patchRadius3dV = [1 1 1]; % [1 1 1]: 3d, [1 1 0]: 2d
imgDiffThresh = 1; 
````
The NGLDM is computed as follows:
```` matlab
ngldmM = calcNGLDM(quantizedM, patchRadius3dV, numGrLevels, imgDiffThresh);
````

Finally, the scalar features from the NGLDM matrix are obtained as follows:

```` matlab
featureS = ngldmToScalarFeatures(ngldmM,numVoxels);
````


## Example
The Run-length (RLM) features can be computed from (i) Scan and Structure stored within CERR's planC data structure and  (ii) Scan and Mask (binary) defining the ROI. Following example demonstrate accessing the scan and the label masks from CERR's planC object:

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

