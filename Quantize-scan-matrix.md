Let `scan3M` be the scan matrix and `mask3M` be the binary mask for the ROI. It can be [accessed](https://github.com/cerr/CERR/wiki/access-scan-and-label-mask-from-planC) from CERR's planC object or input via another application. In order to quantize the scan matrix, the `imquantize_cerr` function is used as follows:
```` matlab
quantizedM = imquantize_cerr(scan3M,numGrLevels, minIntensity,maxIntensity);
````
where `numGrLevels`, `minIntensity`, `maxIntensity` are the number of gray levels, minimum and maximum intensity respectively. `scan3M` can be 3-d or 2-d matrix. 

`NaN` values are assigned to the voxels that are outside the region of interest (ROI) to exclude them from calculation.
```` matlab
quantizedM (~mask3M) = NaN;
````