These features are based on [Haralick](http://ieeexplore.ieee.org/abstract/document/1455597/?reload=true)'s paper.
## Features supported
Following Gray Level Cooccurrence Matrix (GLCM) features can be computed
* Energy
* Joint Entropy
* Joint Maximum
* Joint Average
* Joint Variance
* Contrast
* Inverse Difference Moment 
* Inverse Difference Moment Normalized
* Inverse Difference 
* Inverse Difference Normalized
* Inverse Variance
* Dissimilarity (same as Difference Average)
* Difference Entropy
* Difference Variance
* Difference Average
* Sum Average
* Sum Variance
* Sum Entropy
* Correlation
* Cluster Tendency
* Cluster Shade
* Cluster Prominence
* Haralick Correlation
* Auto Correlation
* First measure of information correlation
* Second measure of information correlation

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
