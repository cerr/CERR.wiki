These include local intensity-based statistical measures, computed over the neighborhood around each voxel, in accordance with the [IBSI](https://arxiv.org/pdf/1612.07003.pdf) standard.

## List of available features
For the set of grey levels Xgl = {Xgl,1, Xgl,2, . . . , Xgl,Nv} of _Nv_ neighboring voxels:

* Min  :  The lowest grey level in Xgl.
* Max  :  The highest grey level in Xgl. 
* <a href="https://www.codecogs.com/eqnedit.php?latex=mean&space;=&space;\frac{\sum_{k=1}^{N_v}X_{gl,k}}{N_v}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?mean&space;=&space;\frac{\sum_{k=1}^{N_v}X_{gl,k}}{N_v}" title="mean = \frac{\sum_{k=1}^{N_v}X_{gl,k}}{N_v}" /></a> 
* Range  
* Standard deviation  
* Variance = \frac{\sum_{k=1}^{N_v}(X_{gl,k - \mu})^2}{N_v} 
* Median  
* Skewness  
* Kurtosis  
* Root Mean Square  
* Total Energy  
* Mean Absolute Deviation  
* Median Absolute Deviation  
* Robust Mean Absolute Deviation  
* Robust Median Absolute Deviation  
* 10th percentile  
* 90th percentile  
* Inter-Quartile Range  
* Quartile coefficient of Dispersion  
* Coefficient of variation  
