These include local intensity-based statistical measures, computed over the neighbourhood around each voxel, in accordance with the [IBSI](https://arxiv.org/pdf/1612.07003.pdf) standard.

## List of available features
For the set of grey levels Xgl = {Xgl,1, Xgl,2, . . . , Xgl,Nv} of _Nv_ neighbouring voxels:

_Min_  :  The lowest grey level in Xgl.

_Max_  :  The highest grey level in Xgl. 

_10th percentile_  : The 10th percentile of Xgl. This is more robust to grey level outliers than the minimum grey level.

_90th percentile_  : The 90th percentile of Xgl. This is more robust to grey level outliers than the maximum grey level.

_Median_ : The sample median of Xgl.

<a href="https://www.codecogs.com/eqnedit.php?latex=*Mean,&space;\&space;\mu&space;=\frac{\sum_{k=1}^{N_v}&space;X_{gl,k}}{N_v}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Mean,&space;\&space;\mu&space;=\frac{\sum_{k=1}^{N_v}&space;X_{gl,k}}{N_v}" title="Mean, \ \mu =\frac{\sum_{k=1}^{N_v} X_{gl,k}}{N_v}" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=Range&space;=&space;\max(X_{gl})&space;-&space;\min(X_{gl})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Range&space;=&space;\max(X_{gl})&space;-&space;\min(X_{gl})" title="Range = \max(X_{gl}) - \min(X_{gl})" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=Variance&space;=&space;\frac{\sum_{k=1}^{N_v}(X_{gl,k&space;-&space;\mu})^2}{N_v}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Variance&space;=&space;\frac{\sum_{k=1}^{N_v}(X_{gl,k&space;-&space;\mu})^2}{N_v}" title="Variance = \frac{\sum_{k=1}^{N_v}(X_{gl,k - \mu})^2}{N_v}" /></a> 

<a href="https://www.codecogs.com/eqnedit.php?latex=Standard&space;\&space;deviation&space;=&space;\sqrt{Variance}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Standard&space;\&space;deviation,&space;\sigma&space;=&space;\sqrt{Variance}" title="Standard \ deviation = \sqrt{Variance}" /></a>  

<a href="https://www.codecogs.com/eqnedit.php?latex=Skewness&space;=&space;\frac{\frac{\sum_{k=1}^{N_v}(X_{gl,k&space;-&space;\mu})^3}{N_v}}&space;{(\frac{\sum_{k=1}^{N_v}(X_{gl,k&space;-&space;\mu})^2}{Nv})^{3/2})}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Skewness&space;=&space;\frac{\frac{\sum_{k=1}^{N_v}(X_{gl,k&space;-&space;\mu})^3}{N_v}}&space;{(\frac{\sum_{k=1}^{N_v}(X_{gl,k&space;-&space;\mu})^2}{Nv})^{3/2})}" title="Skewness = \frac{\frac{\sum_{k=1}^{N_v}(X_{gl,k - \mu})^3}{N_v}} {(\frac{\sum_{k=1}^{N_v}(X_{gl,k - \mu})^2}{Nv})^{3/2})}" /></a>
 
<a href="https://www.codecogs.com/eqnedit.php?latex=Kurtosis&space;=&space;\frac{\frac{\sum_{k=1}^{N_v}(X_{gl,k&space;-&space;\mu})^4}{N_v}}&space;{(\frac{\sum_{k=1}^{N_v}(X_{gl,k&space;-&space;\mu})^2}{Nv})^2)}&space;-&space;3" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Kurtosis&space;=&space;\frac{\frac{\sum_{k=1}^{N_v}(X_{gl,k&space;-&space;\mu})^4}{N_v}}&space;{(\frac{\sum_{k=1}^{N_v}(X_{gl,k&space;-&space;\mu})^2}{Nv})^2)}&space;-&space;3" title="Kurtosis = \frac{\frac{\sum_{k=1}^{N_v}(X_{gl,k - \mu})^4}{N_v}} {(\frac{\sum_{k=1}^{N_v}(X_{gl,k - \mu})^2}{Nv})^2)} - 3" /></a>  

<a href="https://www.codecogs.com/eqnedit.php?latex=Total&space;\&space;energy&space;=&space;\sum_{k=1}^{N_v}&space;X_{gl,k}^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Total&space;\&space;energy&space;=&space;\sum_{k=1}^{N_v}&space;X_{gl,k}^2" title="Total \ energy = \sum_{k=1}^{N_v} X_{gl,k}^2" /></a> 

<a href="https://www.codecogs.com/eqnedit.php?latex=Root&space;\&space;Mean&space;\&space;Square&space;=&space;\sqrt{}\frac{\sum_{k=1}^{N_v}&space;X_{gl,k}^2}{N_v}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Root&space;\&space;Mean&space;\&space;Square&space;=&space;\sqrt{}\frac{\sum_{k=1}^{N_v}&space;X_{gl,k}^2}{N_v}" title="Root \ Mean \ Square = \sqrt{}\frac{\sum_{k=1}^{N_v} X_{gl,k}^2}{N_v}" /></a> 

<a href="https://www.codecogs.com/eqnedit.php?latex=Mean&space;\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_v}|X_{gl,k}-\mu|}{N_v}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Mean&space;\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_v}|X_{gl,k}-\mu|}{N_v}" title="Mean \ absolute \ deviation = \frac{\sum_{k=1}^{N_v}|X_{gl,k}-\mu|}{N_v}" /></a> 

<a href="https://www.codecogs.com/eqnedit.php?latex=Median&space;\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_v}|X_{gl,k}&space;-&space;M|}{N_v}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Median&space;\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_v}|X_{gl,k}&space;-&space;M|}{N_v}" title="Median \ absolute \ deviation = \frac{\sum_{k=1}^{N_v}|X_{gl,k} - M|}{N_v}" /></a>

_Robust Mean Absolute Deviation_  : Mean absolute deviation may be influenced by outliers. To increase robustness,
the set of grey levels can be restricted to those which lie closer to the center of the distribution.  

<a href="https://www.codecogs.com/eqnedit.php?latex=Robust&space;\&space;mean&space;\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_{v,10-90}}|X_{gl,10-90,k}-\bar{X}_{gl,10-90,k}|}{N_{v,10-90}}\\" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Robust&space;\&space;mean&space;\&space;absolute&space;\&space;deviation&space;=&space;\frac{\sum_{k=1}^{N_{v,10-90}}|X_{gl,10-90,k}-\bar{X}_{gl,10-90,k}|}{N_{v,10-90}}\\" title="Robust \ mean \ absolute \ deviation = \frac{\sum_{k=1}^{N_{v,10-90}}|X_{gl,10-90,k}-\bar{X}_{gl,10-90,k}|}{N_{v,10-90}}\\" /></a>  
<a href="https://www.codecogs.com/eqnedit.php?latex=where&space;\&space;X_{gl,10-90}&space;=&space;\{x\in&space;X_{gl}|P_{10}(X_{gl})\leq&space;x\leq&space;P_{90}(X_{gl})&space;\}&space;\&space;and&space;\\&space;X_{gl,10-90}&space;\&space;denotes&space;\&space;the&space;\&space;sample&space;\&space;mean&space;\&space;of&space;\&space;X_{gl,10-90}." target="_blank"><img src="https://latex.codecogs.com/gif.latex?where&space;\&space;X_{gl,10-90}&space;=&space;\{x\in&space;X_{gl}|P_{10}(X_{gl})\leq&space;x\leq&space;P_{90}(X_{gl})&space;\}&space;\&space;and&space;\\&space;X_{gl,10-90}&space;\&space;denotes&space;\&space;the&space;\&space;sample&space;\&space;mean&space;\&space;of&space;\&space;X_{gl,10-90}." title="where \ X_{gl,10-90} = \{x\in X_{gl}|P_{10}(X_{gl})\leq x\leq P_{90}(X_{gl}) \} \ and \\ X_{gl,10-90} \ denotes \ the \ sample \ mean \ of \ X_{gl,10-90}." /></a>


<a href="https://www.codecogs.com/eqnedit.php?latex=Inter-Quartile&space;\&space;Range&space;=&space;P_{75}&space;-&space;P_{25}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Inter-Quartile&space;\&space;Range&space;=&space;P_{75}&space;-&space;P_{25}" title="Inter-Quartile \ Range = P_{75} - P_{25}" /></a>
<a href="https://www.codecogs.com/eqnedit.php?latex=where&space;\&space;P_{25}&space;\&space;and&space;\&space;P_{75}&space;\&space;are&space;\&space;the&space;\&space;25^{th}&space;\&space;and&space;\&space;75^{th}&space;\&space;percentiles&space;\&space;of&space;\&space;X_{gl},&space;respectively." target="_blank"><img src="https://latex.codecogs.com/gif.latex?where&space;\&space;P_{25}&space;\&space;and&space;\&space;P_{75}&space;\&space;are&space;\&space;the&space;\&space;25^{th}&space;\&space;and&space;\&space;75^{th}&space;\&space;percentiles&space;\&space;of&space;\&space;X_{gl},&space;respectively." title="where \ P_{25} \ and \ P_{75} \ are \ the \ 25^{th} \ and \ 75^{th} \ percentiles \ of \ X_{gl}, respectively." /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=Quartile&space;\&space;coefficient&space;\&space;of&space;\&space;Dispersion&space;=&space;\frac{P_{75}-P_{25}}{P_{75}&plus;P_{25}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Quartile&space;\&space;coefficient&space;\&space;of&space;\&space;Dispersion&space;=&space;\frac{P_{75}-P_{25}}{P_{75}&plus;P_{25}}" title="Quartile \ coefficient \ of \ Dispersion = \frac{P_{75}-P_{25}}{P_{75}+P_{25}}" /></a>  


<a href="https://www.codecogs.com/eqnedit.php?latex=Coefficient&space;\&space;of&space;\&space;Variation&space;=&space;\frac{\sigma}{\mu}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Coefficient&space;\&space;of&space;\&space;Variation&space;=&space;\frac{\sigma}{\mu}" title="Coefficient \ of \ Variation = \frac{\sigma}{\mu}" /></a>
