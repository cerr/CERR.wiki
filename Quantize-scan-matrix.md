Quantizing a scan matrix refers to binning the continuous intensities into bins. The bins can be created by fixing the **_number of bins_** or the **_bin width_**.

## Fixed number of bins

The user defines the total number of bins. The scan is then binned into the specified number of bins between min and max intensities. The user has an option to define these min/max intensities or to use min/max from the region of interest. Following example shows the necessary steps to bin scan matrix into the fixed number of bins.

Let `scan3M` be the scan matrix and `mask3M` be the binary mask for the ROI. It can be [accessed](https://github.com/cerr/CERR/wiki/access-scan-and-label-mask-from-planC) from CERR's planC object or input via another application. In order to quantize the scan matrix, the `imquantize_cerr` function is used as follows:
```` matlab
quantizedM = imquantize_cerr(scan3M,numGrLevels, minIntensity,maxIntensity);
````
where `numGrLevels`, `minIntensity`, `maxIntensity` are the number of gray levels, minimum and maximum intensity respectively. `scan3M` can be 3-d or 2-d matrix. `minIntensity` and `maxIntensity` are optional, in which case min/max from the ROI are used.

`NaN` values are assigned to the voxels that are outside the region of interest (ROI) to exclude them from calculation.
```` matlab
quantizedM (~mask3M) = NaN;
````
## Fixed bin width

