The feature definitions are available in [IBSI section 4.7](https://arxiv.org/pdf/1612.07003.pdf#section.4.7)

## Available Run-length features 

**1. Short Run Emphasis (SRE)**
measures the distribution of short runs. Higher value indicates fine textures.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" /></a>
</div>
<br>

**2. Long Run Emphasis (LRE)**
measures the distribution of long runs. Higher value indicates coarse textures.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" /></a>
</div>
<br>

**3. Gray Level Non-Uniformity (GLN)**
measure the distribution of runs over the gray values (Galloway, 1975).  The feature value is low when runs are equally distributed along grey levels. Thus a lower value indicates higher similarity in intensity values.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" title="\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" /></a>
</div>
<br>

**4. Gray Level Non-Uniformity Normalized**
is a normalized version of the grey level non-uniformity feature
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" title="\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" /></a>
</div>
<br>

**5. Run Length Non-Uniformity (RLN)**
measures the distribution of runs over the run lengths (Galloway, 1975). The feature value is low when runs are equally distributed along run lengths. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" title="\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" /></a>
</div>
<br>

**6. Run Length Non-Uniformity Normalized**
normalised version of the run length non-uniformity feature.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" title="\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" /></a>
</div>
<br>

**7. Run Percentage (RP)**
measures the fraction of the number of realized runs and the maximum number of potential runs (Galloway, 1975). Strongly linear or highly uniform ROI volumes produce a low run percentage. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex={\frac{N_z}{N_p}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?{\frac{N_z}{N_p}}" title="{\frac{N_z}{N_p}}" /></a>
</div>
<br>

**8. Low Gray Level Run Emphasis (LGLRE)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" /></a>
</div>
<br>

**9. High Gray Level Run Emphasis (HGLRE)**
is a grey level analogue to long runs emphasis. The feature emphasizes high grey levels
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" /></a>
</div>
<br>

**10. Short Run Low Gray Level Emphasis (SRLGLE)**
emphasizes runs in the upper left quadrant of the GLRLM, where short run lengths and low grey levels are located (Dasarathy and Holder, 1991). 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" /></a>
</div>
<br>

**11. Short Run High Gray Level Emphasis (SRHGLE)**
emphasises runs in the lower left quadrant of the GLRLM, where short run lengths  and  high  grey  levels  are  located  (Dasarathy  and  Holder,  1991).
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" /></a>
</div>
<br>

**12. Long Run Low Gray Level Emphasis (LRLGLE)**
emphasises runs in the upper right quadrant of the GLRLM, where long run lengths and low grey levels are located (Dasarathy and Holder, 1991).
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" /></a>
</div>
<br>

**13. Long Run High Gray Level Emphasis (LRHGLE)**
emphasises runs in the lower right quadrant of the GLRLM, where long run lengths  and  high  grey  levels  are  located  (Dasarathy  and  Holder,  1991). 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" /></a>
</div>
<br>

**14. Grey Level Variance**
measures the variance in runs for the grey levels.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(i&space;-&space;\mu)^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(i&space;-&space;\mu)^2}" title="\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(i - \mu)^2}" /></a>
</div>
<br>

**15. Run Length Variance**
measures the variance in runs for run lengths.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(j&space;-&space;\mu)^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(j&space;-&space;\mu)^2}" title="\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(j - \mu)^2}" /></a>
</div>
<br>

where
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_g" title="N_g" align="middle"/></a> is the total number of gray levels in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_r" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_r" title="N_r" align="middle"/></a> is the total number of run lengths in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_p" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_p" title="N_p" align="middle"/></a> is the total number of voxels in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_z" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_z" title="N_z" align="middle"/></a> is the number of runs in the image in a particular direction.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\textbf{P}(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textbf{P}(i,j)" title="\textbf{P}(i,j)" /></a> is the run length matrix for a particular direction.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{N_z}" title="p(i,j) = \frac{\textbf{P}(i,j)}{N_z}" align="middle"/></a> is the normalized run length matrix for a particular direction.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\mu&space;=&space;\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{i\&space;p(i,j)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu&space;=&space;\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{i\&space;p(i,j)}" title="\mu = \sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{i\ p(i,j)}" align="middle"/></a>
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
Now, let's build the run length matrix. The directional offsets can be obtained using the `getOffsets` function. The input argument to this function tells it to return 3-d or 2-d directional offsets. 13 offsets are computed for 3-d whereas 4 offsets are computed for the 2-d directionality based on the distance criteria of 1 voxel. Currently, the `getOffsets` function returns the directional offsets only for the distance criteria of 1 (immediate neighbors). In order to use the distance criteria other than 1, the user will have to provide the appropriate offsets.
```` matlab
dirFlag = 1; % 1: 3-d, 2: 2-d
offsetsM = getOffsets(dirFlag);
````
The run length matrix can be built separately or combined for each directional offset. The `rlmType` argument to the `calcRLM` function controls this.
```` matlab
rlmType= 2; % 1: combine, 2: separate GLCMs
````
The run length matrix is computed as follows:
```` matlab
rlmM = calcRLM(quantizedM, offsetsM, numGrLevels, rlmType);
````
rlmM is of size `(numGrLevels*numRuns) x 1` for `rlmType = 1`,
or a cell arrray of length `size(offsetsM,1)` containing the RLMs of size `(numGrLevels*numRuns)` for `rlmType = 2`, i.e. each element of cell array containing run length matrix for a row of offsetsM.

Generate flags for individual features
````
rlmFeatC = {'sre',    'lre',    'gln',    'glnNorm',    'rln',    'rlnNorm',    'rp',    'lglre',...
    'hglre',    'srlgle',    'srhgle',    'lrlgle',    'lrhgle',    'glv',    'rlv'};
rlmFlagS = cell2struct(num2cell(ones(size(rlmFeatC))),rlmFeatC,2);

````

Finally, the scalar features from the RLM matrix are obtained as follows:

```` matlab
featureS = rlmToScalarFeatures(rlmM, numVoxels, rlmFlagS);
````

For `rlmType = 2;`, i.e. separate feature calculation per direction, the final feature can be obtained by combining the directional features using the following: average, maximum, minimum, standard deviation and mean absolute deviation. For example, to use the average from all directions:

```` matlab
featureReduceType = 'avg';
featureAvgS = reduceDirFeatures(featureS ,featureReduceType );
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
