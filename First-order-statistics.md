First order statistics describe the grey-level intensity distribution within the region of interest (ROI). These features have been implemented in accordance with the [IBSI Sec 4.3](https://arxiv.org/pdf/1612.07003.pdf#section.4.3).   

**Note**: Discretization is not required. However, intensity-based statistical features are not meaningful if the intensity scale is arbitrary. Hence normalization of intensities to standard units is required for modalities such as MR.

## List of available features
Let X<sub>k</sub> be the intensity of k<sup>th</sup> voxel within the region of interest.

1.  _Min_  :  The lowest intensity in X.

2.  _Max_  :  The highest intensity in X. 

3.  _10th percentile_  : The 10th percentile of X. This is more robust to outliers than the minimum grey level.

4.  _90th percentile_  : The 90th percentile of X. This is more robust to outliers than the maximum grey level.

5.  _Median , M_ : The sample median of X.

6. <a href="https://www.codecogs.com/eqnedit.php?latex=Mean,&space;\&space;\mu&space;=\frac{\sum_{k=1}^{N_v}&space;X_k}{N_v}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Mean,&space;\&space;\mu&space;=\frac{\sum_{k=1}^{N_v}&space;X_k}{N_v}" title="Mean, \ \mu =\frac{\sum_{k=1}^{N_v} X_k}{N_v}" align="middle"/></a>

7.  <a href="https://www.codecogs.com/eqnedit.php?latex=Range&space;=&space;\max(X)&space;-&space;\min(X)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Range&space;=&space;\max(X)&space;-&space;\min(X)" title="Range = \max(X) - \min(X)" align="middle"/></a>

8.  <a href="https://www.codecogs.com/eqnedit.php?latex=Variance&space;=&space;\frac{\sum_{k=1}^{N_v}(X_k&space;-&space;\mu)^2}{N_v}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Variance&space;=&space;\frac{\sum_{k=1}^{N_v}(X_k&space;-&space;\mu)^2}{N_v}" title="Variance = \frac{\sum_{k=1}^{N_v}(X_k - \mu)^2}{N_v}" align="middle"/></a>

9.  <a href="https://www.codecogs.com/eqnedit.php?latex=Standard&space;\&space;deviation&space;=&space;\sqrt{Variance}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Standard&space;\&space;deviation,&space;\sigma&space;=&space;\sqrt{Variance}" title="Standard \ deviation = \sqrt{Variance}" align="middle"/></a>  

10.  <a href="https://www.codecogs.com/eqnedit.php?latex=Skewness&space;=&space;\frac{\frac{\sum_{k=1}^{N_v}(X_k&space;-&space;\mu)^3}{N_v}}&space;{(\frac{\sum_{k=1}^{N_v}(X_k&space;-&space;\mu)^2}{Nv})^{3/2})}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Skewness&space;=&space;\frac{\frac{\sum_{k=1}^{N_v}(X_k&space;-&space;\mu)^3}{N_v}}&space;{(\frac{\sum_{k=1}^{N_v}(X_k&space;-&space;\mu)^2}{Nv})^{3/2})}" title="Skewness = \frac{\frac{\sum_{k=1}^{N_v}(X_k - \mu)^3}{N_v}} {(\frac{\sum_{k=1}^{N_v}(X_k - \mu)^2}{Nv})^{3/2})}" align="middle"/></a>
 
11.  <a href="https://www.codecogs.com/eqnedit.php?latex=Kurtosis&space;=&space;\frac{\frac{\sum_{k=1}^{N_v}(X_k&space;-&space;\mu)^4}{N_v}}&space;{(\frac{\sum_{k=1}^{N_v}(X_k&space;-&space;\mu)^2}{Nv})^2)}&space;-&space;3" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Kurtosis&space;=&space;\frac{\frac{\sum_{k=1}^{N_v}(X_k&space;-&space;\mu)^4}{N_v}}&space;{(\frac{\sum_{k=1}^{N_v}(X_k&space;-&space;\mu)^2}{Nv})^2)}&space;-&space;3" title="Kurtosis = \frac{\frac{\sum_{k=1}^{N_v}(X_k - \mu)^4}{N_v}} {(\frac{\sum_{k=1}^{N_v}(X_k - \mu)^2}{Nv})^2)} - 3" align="middle"/></a>  

12.  <a href="https://www.codecogs.com/eqnedit.php?latex=Energy&space;=&space;\sum_{k=1}^{N_v}&space;X_k^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Energy&space;=&space;\sum_{k=1}^{N_v}&space;X_k^2" title="Energy = \sum_{k=1}^{N_v} X_k^2" align="middle"/></a>

13. <a href="https://www.codecogs.com/eqnedit.php?latex=Total&space;\&space;energy&space;=&space;\sum_{k=1}^{N_v}&space;X_k^2&space;\times&space;voxelVolume" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Total&space;\&space;energy&space;=&space;\sum_{k=1}^{N_v}&space;X_k^2&space;\times&space;voxelVolume" title="Total \ energy = \sum_{k=1}^{N_v} X_k^2 \times voxelVolume" align="middle"/></a>

14. <a href="https://www.codecogs.com/eqnedit.php?latex=Root&space;\&space;Mean&space;\&space;Square&space;=&space;\sqrt{}\frac{\sum_{k=1}^{N_v}&space;X_k^2}{N_v}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Root&space;\&space;Mean&space;\&space;Square&space;=&space;\sqrt{}\frac{\sum_{k=1}^{N_v}&space;X_k^2}{N_v}" title="Root \ Mean \ Square = \sqrt{}\frac{\sum_{k=1}^{N_v} X_k^2}{N_v}" align="middle"/></a> 

15.  <a href="https://www.codecogs.com/eqnedit.php?latex=Mean&space;\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_v}|X_{gl,k}-\mu|}{N_v}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Mean&space;\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_v}|X_{gl,k}-\mu|}{N_v}" title="Mean \ absolute \ deviation = \frac{\sum_{k=1}^{N_v}|X_{gl,k}-\mu|}{N_v}" align="middle"/></a> 

16.  <a href="https://www.codecogs.com/eqnedit.php?latex=Median\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_v}|X_k-median|}{N_v}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Median\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_v}|X_k-median|}{N_v}" title="Median\ absolute \ deviation = \frac{\sum_{k=1}^{N_v}|X_k-median|}{N_v}" align="middle"/></a>

17.  <a href="https://www.codecogs.com/eqnedit.php?latex=Robust&space;\&space;mean&space;\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_{v,10-90}}|X_{gl,10-90,k}-\bar{X}_{gl,10-90,k}|}{N_{v,10-90}}\\" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Robust&space;\&space;mean&space;\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_{v,10-90}}|X_{gl,10-90,k}-\bar{X}_{gl,10-90,k}|}{N_{v,10-90}}\\" title="Robust \ mean \ absolute \ deviation = \frac{\sum_{k=1}^{N_{v,10-90}}|X_{gl,10-90,k}-\bar{X}_{gl,10-90,k}|}{N_{v,10-90}}\\" align="middle"/></a>
<a href="https://www.codecogs.com/eqnedit.php?latex=where&space;\&space;X_{gl,10-90}&space;=&space;\{x\in&space;X_{gl}|P_{10}(X_{gl})\leq&space;x\leq&space;P_{90}(X_{gl})&space;\}&space;\&space;and" target="_blank"><img src="https://latex.codecogs.com/gif.latex?where&space;\&space;X_{gl,10-90}&space;=&space;\{x\in&space;X_{gl}|P_{10}(X_{gl})\leq&space;x\leq&space;P_{90}(X_{gl})&space;\}&space;\&space;and" title="where \ X_{gl,10-90} = \{x\in X_{gl}|P_{10}(X_{gl})\leq x\leq P_{90}(X_{gl}) \} \ and" align="middle"/></a>
<a href="https://www.codecogs.com/eqnedit.php?latex=X_{gl,10-90}&space;\&space;denotes&space;\&space;the&space;\&space;sample&space;\&space;mean&space;\&space;of&space;\&space;X_{gl,10-90}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?X_{gl,10-90}&space;\&space;denotes&space;\&space;the&space;\&space;sample&space;\&space;mean&space;\&space;of&space;\&space;X_{gl,10-90}" title="X_{gl,10-90} \ denotes \ the \ sample \ mean \ of \ X_{gl,10-90}" align="middle"/></a>  
  
18.  <a href="https://www.codecogs.com/eqnedit.php?latex=Inter-Quartile&space;\&space;Range&space;=&space;P_{75}&space;-&space;P_{25}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Inter-Quartile&space;\&space;Range&space;=&space;P_{75}&space;-&space;P_{25}" title="Inter-Quartile \ Range = P_{75} - P_{25}" align="middle"/></a>  
where P<sub>25</sub> and P<sub>75</sub> are the  25<sup>th</sup> and 75<sup>th</sup> percentiles of X<sub>gl</sub>, respectively

19.  <a href="https://www.codecogs.com/eqnedit.php?latex=Quartile&space;\&space;coefficient&space;\&space;of&space;\&space;Dispersion&space;=&space;\frac{P_{75}-P_{25}}{P_{75}&plus;P_{25}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Quartile&space;\&space;coefficient&space;\&space;of&space;\&space;Dispersion&space;=&space;\frac{P_{75}-P_{25}}{P_{75}&plus;P_{25}}" title="Quartile \ coefficient \ of \ Dispersion = \frac{P_{75}-P_{25}}{P_{75}+P_{25}}" align="middle"/></a>  


20.  <a href="https://www.codecogs.com/eqnedit.php?latex=Coefficient&space;\&space;of&space;\&space;Variation&space;=&space;\frac{\sigma}{\mu}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Coefficient&space;\&space;of&space;\&space;Variation&space;=&space;\frac{\sigma}{\mu}" title="Coefficient \ of \ Variation = \frac{\sigma}{\mu}" align="middle"/></a>

21. <a href="https://www.codecogs.com/eqnedit.php?latex=Entropy&space;=&space;-&space;\sum_{k=1}^{N_g_l}&space;p_{gl}\times&space;log2(p_{gl})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Entropy&space;=&space;-&space;\sum_{k=1}^{N_g_l}&space;p_{gl}\times&space;log2(p_{gl})" title="Entropy = - \sum_{k=1}^{N_g_l} p_{gl}\times log2(p_{gl})" align="middle"/></a>
for the set of grey levels X<sub>gl</sub> = {X<sub>gl,1</sub>, X<sub>gl,2</sub>, . . . , X<sub>gl,Nv</sub>} of Nv voxels in the region of interest

## Examples function call

``` matlab
% planC object
global planC

% Structure index
structNum = 1;

% Intensity offset for the Energy feature. For example, 1000 for CT scans, 0 for PET SUVs.
ctOffset = 1000;

% Bin-width for Entropy feature. For example, 25 HU for CT scans, 0.2 for PET SUVs.
binWidth = 25; 

% Call the first order feature calculation function
statsFeatureS = radiomics_first_order_stats(planC,structNum,ctOffset,binWidth);
```
