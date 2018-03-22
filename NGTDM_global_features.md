The feature definitions are available in [IBSI section 4.10](https://arxiv.org/pdf/1612.07003.pdf#section.4.10)

## List of available features 

**1. Coarseness**
is an inverse measure of the level of the spatial rate of change in intensity (Amadasun and King, 1989). A higher value indicates a lower spatial change rate and a locally more uniform texture.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{1}{\sum^{N_g}_{i=1}{p_{i}s_{i}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{1}{\sum^{N_g}_{i=1}{p_{i}s_{i}}}" title="\frac{1}{\sum^{N_g}_{i=1}{p_{i}s_{i}}}" /></a>
</div>
<br>

**2. Contrast**
depends on the dynamic range of the grey levels as well as the spatial frequency of intensity changes (Amadasun and King, 1989). Higher value indicates large changes between voxels and their neighborhood.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\small&space;\left(\frac{1}{N_{g,p}(N_{g,p}-1)}\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_g}_{j=1}{p_{i}p_{j}(i-j)^2}\right)&space;\left(\frac{1}{N_{v,p}}\displaystyle\sum^{N_g}_{i=1}{s_i}\right)\text{,&space;where&space;}p_i&space;\neq&space;0,&space;p_j&space;\neq&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\small&space;\left(\frac{1}{N_{g,p}(N_{g,p}-1)}\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_g}_{j=1}{p_{i}p_{j}(i-j)^2}\right)&space;\left(\frac{1}{N_{v,p}}\displaystyle\sum^{N_g}_{i=1}{s_i}\right)\text{,&space;where&space;}p_i&space;\neq&space;0,&space;p_j&space;\neq&space;0" title="\small \left(\frac{1}{N_{g,p}(N_{g,p}-1)}\displaystyle\sum^{N_g}_{i=1}\displaystyle\sum^{N_g}_{j=1}{p_{i}p_{j}(i-j)^2}\right) \left(\frac{1}{N_{v,p}}\displaystyle\sum^{N_g}_{i=1}{s_i}\right)\text{, where }p_i \neq 0, p_j \neq 0" /></a>
</div>
<br>

**3. Busyness**
measures changes in grey levels between neighboring voxels. A higher value indicates rapid changes of intensity between pixels and its neighborhood.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i&space;=&space;1}{p_{i}s_{i}}}{\sum^{N_g}_{i&space;=&space;1}\sum^{N_g}_{j&space;=&space;1}{|ip_i&space;-&space;jp_j|}}\text{,&space;where&space;}p_i&space;\neq&space;0,&space;p_j&space;\neq&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i&space;=&space;1}{p_{i}s_{i}}}{\sum^{N_g}_{i&space;=&space;1}\sum^{N_g}_{j&space;=&space;1}{|ip_i&space;-&space;jp_j|}}\text{,&space;where&space;}p_i&space;\neq&space;0,&space;p_j&space;\neq&space;0" title="\frac{\sum^{N_g}_{i = 1}{p_{i}s_{i}}}{\sum^{N_g}_{i = 1}\sum^{N_g}_{j = 1}{|ip_i - jp_j|}}\text{, where }p_i \neq 0, p_j \neq 0" /></a>
</div>
<br>

**4. Complexity**
measures non-uniformity and rapid changes in grey levels. A higher value indicates non-uniform and rapid changes in grey levels.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{1}{N_{v,p}}\displaystyle\sum^{N_g}_{i&space;=&space;1}\displaystyle\sum^{N_g}_{j&space;=&space;1}{|i&space;-&space;j|&space;\frac{p_{i}s_{i}&space;&plus;&space;p_{j}s_{j}}{p_i&space;&plus;&space;p_j}}\text{,&space;where&space;}p_i&space;\neq&space;0,&space;p_j&space;\neq&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{1}{N_{v,p}}\displaystyle\sum^{N_g}_{i&space;=&space;1}\displaystyle\sum^{N_g}_{j&space;=&space;1}{|i&space;-&space;j|&space;\frac{p_{i}s_{i}&space;&plus;&space;p_{j}s_{j}}{p_i&space;&plus;&space;p_j}}\text{,&space;where&space;}p_i&space;\neq&space;0,&space;p_j&space;\neq&space;0" title="\frac{1}{N_{v,p}}\displaystyle\sum^{N_g}_{i = 1}\displaystyle\sum^{N_g}_{j = 1}{|i - j| \frac{p_{i}s_{i} + p_{j}s_{j}}{p_i + p_j}}\text{, where }p_i \neq 0, p_j \neq 0" /></a>
</div>
<br>

**5. Strength**
[Aetrs et al 2014] measures the primitives in an image. Its value is high when the primitives are easily defined and visible, i.e. an image with slow change in intensity but more large coarse differences in gray level intensities.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i&space;=&space;1}\sum^{N_g}_{j&space;=&space;1}{(p_i&space;&plus;&space;p_j)(i-j)^2}}{\sum^{N_g}_{i&space;=&space;1}{s_i}}\text{,&space;where&space;}p_i&space;\neq&space;0,&space;p_j&space;\neq&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i&space;=&space;1}\sum^{N_g}_{j&space;=&space;1}{(p_i&space;&plus;&space;p_j)(i-j)^2}}{\sum^{N_g}_{i&space;=&space;1}{s_i}}\text{,&space;where&space;}p_i&space;\neq&space;0,&space;p_j&space;\neq&space;0" title="\frac{\sum^{N_g}_{i = 1}\sum^{N_g}_{j = 1}{(p_i + p_j)(i-j)^2}}{\sum^{N_g}_{i = 1}{s_i}}\text{, where }p_i \neq 0, p_j \neq 0" /></a>
</div>
<br>

where

<a href="https://www.codecogs.com/eqnedit.php?latex=n_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?n_i" title="n_i" align="middle"/></a> is the number of voxels with gray level i.
<br>

<a href="https://www.codecogs.com/eqnedit.php?latex=N_{v,p}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_{v,p}" title="N_{v,p}" align="middle"/></a> is the number of voxels with a valid region; at least 1 neighbor.
<br>

<a href="https://www.codecogs.com/eqnedit.php?latex=p_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_i" title="p_i" align="middle"/></a> is the the gray level probability.
<br>

<a href="https://www.codecogs.com/eqnedit.php?latex=s_i&space;=&space;\left\{&space;{\begin{array}&space;{rcl}&space;\sum^{n_i}{|i-\bar{A}_i|}&space;&&space;\mbox{for}&space;&&space;n_i&space;\neq&space;0&space;\\&space;0&space;&&space;\mbox{for}&space;&&space;n_i&space;=&space;0&space;\end{array}}\right." target="_blank"><img src="https://latex.codecogs.com/gif.latex?s_i&space;=&space;\left\{&space;{\begin{array}&space;{rcl}&space;\sum^{n_i}{|i-\bar{A}_i|}&space;&&space;\mbox{for}&space;&&space;n_i&space;\neq&space;0&space;\\&space;0&space;&&space;\mbox{for}&space;&&space;n_i&space;=&space;0&space;\end{array}}\right." title="s_i = \left\{ {\begin{array} {rcl} \sum^{n_i}{|i-\bar{A}_i|} & \mbox{for} & n_i \neq 0 \\ 0 & \mbox{for} & n_i = 0 \end{array}}\right." align="middle"/></a> is the sum of absolute differences for gray level i.
<br>

<a href="https://www.codecogs.com/eqnedit.php?latex=N_{g,p}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_{g,p}" title="N_{g,p}" align="middle"/></a> is the number of gray levels where <a href="https://www.codecogs.com/eqnedit.php?latex=p_i&space;\neq&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_i&space;\neq&space;0" title="p_i \neq 0" /></a>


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
Now, let's build the neighborhood gray tone difference (NGTDM) matrix. The NGTDM can be built using 2-d or 3-d neighborhoods. The `patchRadius3dV` argument to the `calcNGTDM` function controls this.
```` matlab
patchRadius3dV= [1 1 1]; % [1 1 1]: 3d, [1 1 0]: 2d
````
The NGTDM is computed as follows:
```` matlab
[s,p] = calcNGTDM(quantizedM, patchRadius3dV, numGrLevels);
````

Generate flags for individual features
````
szmFeatC = {'sae',    'lae',    'gln',    'glv',    'szv',    'glnNorm',    'szn',    'sznNorm',...
    'zp',    'lglze',    'hglze',    'salgle',    'sahgle',    'lalgle',    'larhgle'};
szmFlagS = cell2struct(num2cell(ones(size(szmFeatC ))),szmFeatC,2);
````

Finally, the scalar features from the NGTDM matrix are obtained as follows:

```` matlab
featureS = ngtdmToScalarFeatures(s,p,numVoxels);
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

