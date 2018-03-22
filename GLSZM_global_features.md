The feature definitions are available in [IBSI section 4.8](https://arxiv.org/pdf/1612.07003.pdf#section.4.8)

## List of available features 

**1. Small Area Emphasis (SAE)**
emphasizes small zones. A higher value indicates fine texture.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" /></a>
</div>
<br>

**2. Large Area Emphasis (LAE)**
emphasizes large zones. A higher value indicates coarse texture.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" /></a>
</div>
<br>

**3. Gray Level Non-Uniformity (GLN)**
measures the distribution of zone counts over the grey values. The feature value is low when zone counts are equally distributed along grey levels. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\left(\sum^{N_s}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\left(\sum^{N_s}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" title="\frac{\sum^{N_g}_{i=1}\left(\sum^{N_s}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" /></a>
</div>
<br>

**4. Gray Level Non-Uniformity Normalized**
is a normalised version of the grey level non-uniformity feature.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\left(\sum^{N_s}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\left(\sum^{N_s}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" title="\frac{\sum^{N_g}_{i=1}\left(\sum^{N_s}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" /></a>
</div>
<br>

**5. Size Zone Non-Uniformity (SZN)**
measures the distribution of zone counts over the different zone sizes. Zone size non-uniformity is low when zone counts are equally distributed along zone sizes.  
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_s}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_s}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" title="\frac{\sum^{N_s}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" /></a>
</div>

**6. Size Zone Non-Uniformity Normalized**
normalised version of zone size non-uniformity. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_s}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_s}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" title="\frac{\sum^{N_s}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" /></a>
</div>
<br>

**7. Zone Percentage (ZP)**
measures the fraction of the number of realized zones and the maximum number of potential zones.  Highly uniform ROIs produce a low zone percentage.  
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{N_z}{N_p}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{N_z}{N_p}" title="\frac{N_z}{N_p}" /></a>
</div>
<br>

**8. Low Gray Level Zone Emphasis (LGLZE)**
is a grey level analogue to small zone emphasis. Instead of small zone sizes, low grey levels are emphasized. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" /></a>
</div>
<br>

**9. High Gray Level Zone Emphasis (HGLZE)**
is a grey level analogue to large zone emphasis. The feature emphasises high grey levels.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" /></a>
</div>
<br>

**10. Small Area Low Gray Level Emphasis (SALGLE)**
emphasizes zone counts within the upper left quadrant of the GLSZM, where small zone sizes and low grey levels are located. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" /></a>
</div>
<br>

**11. Small Area High Gray Level Emphasis (SAHGLE)**
emphasizes zone counts in the lower left quadrant of the GLSZM, where small zone sizes and high grey levels are located. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" /></a>
</div>
<br>

**12. Large Area Low Gray Level Emphasis (LALGLE)**
emphasizes zone counts in the upper right quadrant of the GLSZM, where large zone sizes and low grey levels are located. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" /></a>
</div>
<br>

**13. Large Area High Gray Level Emphasis (LAHGLE)**
emphasizes zone counts in the lower right quadrant of the GLSZM, where large zone sizes and high grey levels are located. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_s}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" /></a>
</div>
<br>

**14. Grey Level Variance**
measures the variance in zone counts for the grey levels. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_s}_{j=1}{p(i,j)(i&space;-&space;\mu)^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_s}_{j=1}{p(i,j)(i&space;-&space;\mu)^2}" title="\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_s}_{j=1}{p(i,j)(i - \mu)^2}" /></a>
</div>
<br>

**15. Size Zone Variance**
measures the variance in zone counts for the different zone sizes.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_s}_{j=1}{p(i,j)(j&space;-&space;\mu)^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_s}_{j=1}{p(i,j)(j&space;-&space;\mu)^2}" title="\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_s}_{j=1}{p(i,j)(j - \mu)^2}" /></a>
</div>
<br>

where
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_g" title="N_g" align="middle"/></a> is the total number of gray levels in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_s" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_s" title="N_s" /></a> is the total number of zone sizes in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_p" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_p" title="N_p" align="middle"/></a> is the total number of voxels in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_z" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_z" title="N_z" align="middle"/></a> is the number of zones in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\textbf{P}(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textbf{P}(i,j)" title="\textbf{P}(i,j)" /></a> is the size zone matrix.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{N_z}" title="p(i,j) = \frac{\textbf{P}(i,j)}{N_z}" align="middle"/></a> is the normalized size zone matrix.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\mu&space;=&space;\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_s}_{j=1}{p(i,j)i}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu&space;=&space;\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_s}_{j=1}{p(i,j)i}" title="\mu = \displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_s}_{j=1}{p(i,j)i}" /></a>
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
Number of voxels (required for run percentage calculation)
````
numVoxels = sum(~isnan(quantizedM(:)));
````
Now, let's build the size zone matrix. The size zone matrix can be built using 2-d or 3-d zones. The `szmType` argument to the `calcSZM` function controls this.
```` matlab
szmType = 1; % 1: 3d, 2: 2d
````
The size zone matrix is computed as follows:
```` matlab
szmM = calcSZM(quantizedM, numGrLevels, szmType);
````

szmM is of size `(numGrLevels x numZoneSizes)

Generate flags for individual features
````
szmFeatC = {'sae',    'lae',    'gln',    'glv',    'szv',    'glnNorm',    'szn',    'sznNorm',...
    'zp',    'lglze',    'hglze',    'salgle',    'sahgle',    'lalgle',    'larhgle'};
szmFlagS = cell2struct(num2cell(ones(size(szmFeatC ))),szmFeatC,2);
````

Finally, the scalar features from the SZM matrix are obtained as follows:

```` matlab
featureS = szmToScalarFeatures(szmM,numVoxels,szmFlagS);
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
