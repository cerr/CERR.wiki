These features contain information about image textural characteristics like homogeneity, gray-tone linear dependencies, contrast, number and nature of boundaries present, and the complexity of the image [ [[1|Haralick-texture-features#Haralickref]] ]. 

## Index
* [Available features](https://github.com/cerr/CERR/wiki/Haralick-texture-features/_edit#available-features)
* [Notation](https://github.com/cerr/CERR/wiki/Haralick-texture-features/_edit#notation)
* [Implementation](https://github.com/cerr/CERR/wiki/Haralick-texture-features/_edit#notes-on-implementation)
* [Filter parameters](https://github.com/cerr/CERR/wiki/Haralick-texture-features/_edit#filter-parameters)
* [Usage](https://github.com/cerr/CERR/wiki/Haralick-texture-features/_edit#usage)

## Available features 
The following Haralick textures are available in CERR, as defined in [ [[1|Haralick-texture-features#Haralickref]] ] and [ [[2|Haralick-texture-features#ITKref]] ]:

**1. Energy**  

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_1&space;=&space;\sum_i\sum_j&space;\{p(i,j)\}^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_1&space;=&space;\sum_i\sum_j&space;\{p(i,j)\}^2" title="f_1 = \sum_i\sum_j \{p(i,j)\}^2" /></a>
</div>

**2. Entropy**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_2&space;=&space;-\sum_i&space;\sum_j&space;p(i,j)&space;\log_2(p(i,j))&space;\&space;or&space;\&space;0&space;\&space;if&space;\&space;p(i,j)=0." target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_2&space;=&space;-\sum_i&space;\sum_j&space;p(i,j)&space;\log_2(p(i,j))&space;\&space;or&space;\&space;0&space;\&space;if&space;\&space;p(i,j)=0." title="f_2 = -\sum_i \sum_j p(i,j) \log_2(p(i,j)) \ or \ 0 \ if \ p(i,j)=0." /></a>
</div>

**3. Correlation**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_3&space;=&space;\frac{\sum_i&space;\sum_j&space;(i-\mu)(j-\mu)&space;p(i,j)}{\sigma^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_3&space;=&space;\frac{\sum_i&space;\sum_j&space;(i-\mu)(j-\mu)&space;p(i,j)}{\sigma^2}" title="f_3 = \frac{\sum_i \sum_j (i-\mu)(j-\mu) p(i,j)}{\sigma^2}" /></a>
</div>

**4. Inverse difference moment**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_5&space;=&space;{\frac{p(i,j)}{1&space;&plus;&space;(i-j)^2}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_4&space;=&space;{\frac{p(i,j)}{1&space;&plus;&space;(i-j)^2}}" title="f_5 = {\frac{p(i,j)}{1 + (i-j)^2}}" /></a>
</div>

**5. Inertia**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_5&space;=&space;\sum_i&space;\sum_j&space;(i-j)^2&space;p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_5&space;=&space;\sum_i&space;\sum_j&space;(i-j)^2&space;p(i,j)" title="f_5 = \sum_i \sum_j (i-j)^2 p(i,j)" /></a>
</div>

**6. Sum average**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_6&space;=&space;\sum&space;_{i=2}^{2N_g}&space;i&space;p_{x&plus;y}(i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_6&space;=&space;\sum&space;_{i=2}^{2N_g}&space;i&space;p_{x&plus;y}(i)" title="f_6 = \sum _{i=2}^{2N_g} i p_{x+y}(i)" /></a>
</div>

**7. Cluster shade**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_7&space;=&space;\sum_i&space;\sum_j&space;((i-\mu)&plus;(j-\mu))^3&space;p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_7&space;=&space;\sum_i&space;\sum_j&space;((i-\mu)&plus;(j-\mu))^3&space;p(i,j)" title="f_7 = \sum_i \sum_j ((i-\mu)+(j-\mu))^3 p(i,j)" /></a>
</div>

**8. Cluster prominence**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_8&space;=&space;\sum_i&space;\sum_j&space;((i-\mu)&plus;(j-\mu))^4&space;p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_8&space;=&space;\sum_i&space;\sum_j&space;((i-\mu)&plus;(j-\mu))^4&space;p(i,j)" title="f_8 = \sum_i \sum_j ((i-\mu)+(j-\mu))^4 p(i,j)" /></a>
</div>


**9. Haralick's correlation**

<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=f_9&space;=&space;\frac{\sum_i&space;\sum_j&space;(ij)&space;p(i,j)&space;-&space;\mu_t^2}{\sigma_t^2}&space;\\" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_9&space;=&space;\frac{\sum_i&space;\sum_j&space;(ij)&space;p(i,j)&space;-&space;\mu_t^2}{\sigma_t^2}&space;\\" title="f_9 = \frac{\sum_i \sum_j (ij) p(i,j) - \mu_t^2}{\sigma_t^2} \\" /></a>
</div>

where <a href="https://www.codecogs.com/eqnedit.php?latex=\mu_t" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_t" title="\mu_t" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\sigma_t" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma_t" title="\sigma_t" /></a> are the mean and standard deviation of the row (or column, due to symmetry) sums.

## Notation

<a href="https://www.codecogs.com/eqnedit.php?latex=p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(i,j)" title="p(i,j)" /></a>   :  (i,j)<sup>th</sup> entry in a normalized Gray-Level Co-Occurrence Matrix (GLCM). The GLCM records the distribution of co-occurring intensities at a specified offset between pixels.

<a href="https://www.codecogs.com/eqnedit.php?latex=N_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_g" title="N_g" /></a>    :  Number of distinct gray levels in the quantizedimage.

<a href="https://www.codecogs.com/eqnedit.php?latex=\mu&space;=&space;\sum_i&space;\sum_j&space;ip(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu&space;=&space;\sum_i&space;\sum_j&space;ip(i,j)" title="\mu = \sum_i \sum_j ip(i,j)" /></a>.

<a href="https://www.codecogs.com/eqnedit.php?latex=\sigma&space;=&space;\sum_i&space;\sum_j&space;(i-\mu)^2p(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma&space;=&space;\sum_i&space;\sum_j&space;(i-\mu)^2p(i,j)" title="\sigma = \sum_i \sum_j (i-\mu)^2p(i,j)" /></a>.

<a href="https://www.codecogs.com/eqnedit.php?latex=p_{x&plus;y}(k)=&space;\sum_{i=1}^{N_g}&space;{\sum_{j=1}^{N_g}}_{i&plus;j=k}&space;p(i,j),&space;\&space;\&space;k&space;=2,3,...,2N_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_{x&plus;y}(k)=&space;\sum_{i=1}^{N_g}&space;{\sum_{j=1}^{N_g}}_{i&plus;j=k}&space;p(i,j),&space;\&space;\&space;k&space;=2,3,...,2N_g" title="p_{x+y}(k)= \sum_{i=1}^{N_g} {\sum_{j=1}^{N_g}}_{i+j=k} p(i,j), \ \ k =2,3,...,2N_g" /></a> 

<a href="https://www.codecogs.com/eqnedit.php?latex=p_{x-y}(k)=&space;\sum_{i=1}^{N_g}&space;{\sum_{j=1}^{N_g}}_{|i-j|=k}&space;P(i,j),&space;\&space;\&space;k&space;=0,1,...,N_g-1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_{x-y}(k)=&space;\sum_{i=1}^{N_g}&space;{\sum_{j=1}^{N_g}}_{|i-j|=k}&space;P(i,j),&space;\&space;\&space;k&space;=0,1,...,N_g-1" title="p_{x-y}(k)= \sum_{i=1}^{N_g} {\sum_{j=1}^{N_g}}_{|i-j|=k} p(i,j), \ \ k =0,1,...,N_g-1" /></a>



## Notes on implementation

* CERR uses array indexing to speed up texture calculation, resulting in computation times that are competitive with the ITK library. This implementation also works with multiple CPUs, and the computation time can be further reduced by using multiple processor threads.

* Texture computation depends on several parameters: (1) directionality, (2) image quantization,
(3) patch-size defining the neighborhood, (4) handling of edge voxels within the region of interest, (5) averaging co-occurrence matrix vs. texture features across different directions etc. CERR provides a graphical user interface to input these parameters, and visualize their impact on the resulting texture maps. 

* CERR uses Texture Volume Histograms to reduce the Haralick texture maps into scalar features. This lets users make use of the entire distribution of texture values within the region of interest, rather than using just the mean and the standard deviations. 

## Filter parameters

* Required  
NumLevels: No. gray levels  
PatchSize: Patch size [numRows, numCols, numSlices]  
Directionality: 1- 3D, 2 - 2D  
Type: 'Entropy','Energy','Sum Avg','Homogeneity','Contrast','Correlation','Cluster Shade','Cluster Promincence', 'Haralick Correlation' or 'All'  

* Optional parameters for image quantization    
minIntensity  
maxIntensity  
binWidth  

## Usage 
Filters can be applied by manually creating a dictionary of parameters or passing them via JSON-format configuration files.  

* **Dictionaries** are created using the syntax: 
```matlab
paramS.<parameter_name>.val = <value>;
```  

where `parameter_name` is one of the supported filter parameters listed above and `value`, one of the associated arguments.

* **Sample filter configuration**  
The following settings can be used to (1) obtain a Haralick texture map after cropping around the specified structure  and (2) calculate first-order statistics from the filtered image.


```json 
{

"structures": ["ROI"],

"imageType": {
  		   "HaralickCooccurance": {
			    	    "NumLevels": 64,
				    "PatchSize":[5,5,5],
				    "Directionality": "1",
                                    "Type": "Entropy",      
                                    "minIntensity": -1000,
                                    "maxIntensity": 400,  
                                    "binWidth": 20  
			        }
	    },

"settings": {		   

                   "padding": {
                                "cropToMaskBounds": "yes",
                                "method": "mirror",  
                                "size": [2,2,2]
                              },


                   "firstOrder": { 
				       "offsetForEnergy": 0,
                                       "binNumEntropy":64
                                 }

	    }

}
```
Configurations are parsed and converted to parameter dictionaries using

```matlab
paramFile = 'Path/to/config_file.json'
paramS = getRadiomicsParamTemplate(paramFile);

```

### Generating filtered images
``` matlab
global planC
strNum = 1;
scanNum = [];  % leave empty when passing structNum to automatically identify associated scan index
planC = generateTextureMapFromPlanC(planC,scanNum,strNum,paramS)
```

### Extracting radiomic features
``` matlab
global planC
scanNum  = 1;
strNum = 2; 
featureS = calcGlobalRadiomicsFeatures(scanNum, structNum, paramS, planC);
```




***

## References  
1. Haralick, Robert M., and Karthikeyan Shanmugam. "Textural features for image classification." IEEE Transactions on systems, man, and cybernetics 6 (1973). <a name="Haralickref"></a> 

2. T.S. Yoo, M. J. Ackerman, W. E. Lorensen, W. Schroeder, V. Chalana, S. Aylward, D. Metaxas, R. Whitaker. Engineering and Algorithm Design for an Image Processing API: A Technical Report on ITK - The Insight Toolkit. In Proc. of Medicine Meets Virtual Reality, J. Westwood, ed., IOS Press Amsterdam pp 586-592 (2002).  <a name="ITKref"></a> 